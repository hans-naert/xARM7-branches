# Blokschema: aansturing van de xArm7

Dit schema beschrijft de **huidige code van de branch `brighten`**, vooral
[`dambord_move.py`](brighten/src/dambord_move.py). Het is geen schema van alle
branches of van een toekomstige geïntegreerde oplossing. De pijlen stellen
gegevens of opdrachten voor; ze tonen niet alle interne onderdelen van ROS 2.
Voor de container- en netwerkstructuur, zie
[robot-architectuur.md](robot-architectuur.md).

## Van damzet naar armbeweging

```mermaid
flowchart TD
    Gebruiker["Gebruiker: voert zet in"]
    Spel["dambord_move.py<br/>spel en bordposities"]
    Berekening["Eigen kinematica en controles<br/>FK, IK, Jacobiaan, zones en limieten"]
    ArmPlan["Arm: vraag planning aan"]
    Plan["ROS-service /xarm_joint_plan"]
    MoveIt["xArm planner / MoveIt<br/>plant een traject"]
    PlanOK{"Planning geslaagd?"}
    Stop["Stop: beweging niet uitvoeren"]
    ArmUit["Arm: kies uitvoeringsweg"]
    Keuze{"Is /xarm/set_servo_angle<br/>beschikbaar?"}
    Servo["ROS-service<br/>/xarm/set_servo_angle"]
    Driver["xArm ROS-driver<br/>en robotcontroller"]
    Robot["Fysieke xArm7"]
    Exec["ROS-service /xarm_exec_plan"]
    Sim["Simulatie: uitvoering van<br/>het geplande traject"]
    Toestand["ROS-topic /xarm/joint_states<br/>of /joint_states"]
    Scene["MoveIt Planning Scene<br/>bord en schijven"]
    RViz["RViz<br/>visualisatie"]

    Gebruiker -->|"bijv. C3-D4"| Spel
    Spel -->|"doelpositie x, y, z"| Berekening
    Berekening -->|"doelgewrichtshoeken"| ArmPlan
    ArmPlan -->|"gewrichtshoeken plannen"| Plan
    Plan --> MoveIt
    Scene -.->|"omgeving voor planning"| MoveIt
    MoveIt -->|"planningsresultaat"| PlanOK
    PlanOK -->|"nee"| Stop
    PlanOK -->|"ja"| ArmUit
    ArmUit --> Keuze
    Keuze -->|"ja"| Servo
    Servo -->|"doelgewrichtshoeken"| Driver
    Driver --> Robot
    Keuze -->|"nee"| Exec
    Exec -->|"voer gepland traject uit"| Sim
    Robot -.->|"gewrichtstoestand"| Toestand
    Sim -.->|"gewrichtstoestand"| Toestand
    Toestand -.->|"actuele gewrichtshoeken"| Berekening
    Spel <-->|"/get_planning_scene en<br/>/apply_planning_scene"| Scene
    Scene -.-> RViz
    Toestand -.-> RViz
```

Lees het schema van boven naar beneden: berekenen, plannen, controleren of
de planning geslaagd is en pas dan een uitvoeringsweg kiezen. De twee
`Arm`-blokken zijn stappen in dezelfde Python-klasse, geen aparte modules
die tegelijk werken. De stippellijnen tonen informatie die gebruikt of
weergegeven wordt, niet de volgorde van de opdrachten.

Een gewone beweging wordt eerst door de eigen IK en controles van het script
omgezet naar doelgewrichtshoeken. Daarna vraagt het script via
`/xarm_joint_plan` een planning. Na een geslaagde planning kiest het script
de uitvoeringsweg op basis van **beschikbaarheid van de service**
`/xarm/set_servo_angle`, niet rechtstreeks op basis van een gekozen modus.
Tijdens de initiële beweging omhoog bestaat ook een codepad dat de
planningsaanvraag overslaat.

Bij de fysieke service stuurt het script de **doelhoeken rechtstreeks** via
`/xarm/set_servo_angle`. Het stuurt daar niet het door MoveIt geplande traject
naartoe. Als die service niet beschikbaar is, gebruikt het
`/xarm_exec_plan` om het geplande traject uit te voeren; dit is het
simulatiepad dat de code beschrijft.

**Belangrijk:** een succesvolle planning garandeert in het directe
aansturingspad niet dat de fysieke robot het door MoveIt gecontroleerde
traject volgt. Dit aandachtspunt staat ook in
[`feedback.md`](main/feedback.md). Test niet op de fysieke robot zonder
afzonderlijke veiligheidsbeoordeling.

## Grijper en planning scene

```mermaid
flowchart TD
    Spel["dambord_move.py<br/>pak of plaats schijf"]
    Gripper["Gripper-klasse<br/>open of sluit"]
    Direct["/xarm/set_gripper_position<br/>indien beschikbaar"]
    Planner["/xarm_gripper_joint_plan<br/>en /xarm_gripper_exec_plan"]
    Actie["/xarm_gripper_traj_controller/<br/>follow_joint_trajectory"]
    Greep["Fysieke of gesimuleerde grijper"]
    Scene["MoveIt Planning Scene<br/>schijf vastmaken of loslaten"]
    RViz["RViz"]

    Spel --> Gripper
    Gripper -->|"eerste keuze"| Direct
    Gripper -->|"anders, indien beschikbaar"| Planner
    Gripper -->|"anders, indien beschikbaar"| Actie
    Direct --> Greep
    Planner --> Greep
    Actie --> Greep
    Spel -->|"scene bijwerken"| Scene
    Scene -.-> RViz
```

De code probeert de drie grijperinterfaces in de getoonde volgorde. Als er
geen gevonden wordt, wordt de aparte grijperaansturing overgeslagen. Het
bijwerken van de planning scene is een **aparte** handeling: een virtueel
vastgemaakte schijf bewijst op zichzelf niet dat de fysieke grijper ze vast
heeft. Volgens de feedback rapporteerden de MoveIt-gripperservices bij een
test succes zonder zichtbare beweging; de trajectory-action werkte bij die
afzonderlijke test wel.

## Opstarten

[`entrypoint.sh`](brighten/entrypoint.sh) kan een planner of Servo starten,
voor simulatie of voor een fysieke robot. Daarnaast probeert
`dambord_move.py` zelf een bestaande planner te vinden of er een te starten.
Het script probeert een bereikbare fysieke robot te gebruiken en valt anders
terug op de offline planner. **Ga dus niet ervan uit dat het script altijd
in simulatie start.**

[`dambord_setup.py`](brighten/src/dambord_setup.py) kan de bordopstelling
voorbereiden en gebruikt daarvoor onderdelen uit `dambord_move.py`. Het
bewegingsscript kan zelf ook het bord en de schijven in de planning scene
plaatsen.

## Bekijken in VS Code

Open dit Markdown-bestand en kies **Markdown: Open Preview** via
`Ctrl+Shift+P`, of gebruik `Ctrl+Shift+V`. De Mermaid-code wordt dan als
blokschema weergegeven als Mermaid-ondersteuning beschikbaar is. De
diagrammen blijven als tekst bewerkbaar in dit bestand.
