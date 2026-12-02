# Aansturing van de xArm7 (`brighten`)

Dit document toont stap voor stap hoe een ingevoerde damzet wordt omgezet in een beweging van de xArm7-robotarm en de grijper in [`brighten/src/dambord_move.py`](brighten/src/dambord_move.py).

> **Zie ook:**
> - [robot-architectuur.md](robot-architectuur.md) voor de Docker-container, netwerk- en processtructuur.
> - [robot-begrippen.md](robot-begrippen.md) voor uitleg over FK, IK, Jacobiaan en MoveIt.
> - [ros-begrippen.md](ros-begrippen.md) voor uitleg over ROS 2-topics, services en actions.
> - [feedback.md](main/feedback.md) voor de review-opmerkingen over fysieke aansturing en de grijper.

*(Dit schema beschrijft uitsluitend de huidige `brighten`-branch, niet alle branches of de toekomstige geïntegreerde versie.)*

---

## 1. Van damzet naar armbeweging

```mermaid
flowchart TD
    Gebruiker["Gebruiker<br/>voert zet in (bijv. C3-D4)"]
    Spel["dambord_move.py<br/>spel- en bordposities"]
    Berekening["Eigen kinematica & controles<br/>FK, IK, Jacobiaan, zones en limieten"]
    ArmPlan["Arm-klasse (stap 1)<br/>vraag planning aan"]
    Plan["ROS-service<br/>/xarm_joint_plan"]
    MoveIt["xArm planner / MoveIt<br/>berekent traject"]
    PlanOK{"Planning geslaagd?"}
    Stop["Stop: beweging niet uitvoeren"]
    ArmUit["Arm-klasse (stap 2)<br/>kies uitvoeringsweg"]
    Keuze{"Is /xarm/set_servo_angle<br/>beschikbaar?"}
    Servo["ROS-service<br/>/xarm/set_servo_angle"]
    Driver["xArm ROS-driver<br/>en robotcontroller"]
    Robot["Fysieke xArm7"]
    Exec["ROS-service<br/>/xarm_exec_plan"]
    Sim["Simulatie<br/>voert gepland traject uit"]
    Toestand["ROS-topic<br/>/xarm/joint_states of /joint_states"]
    Scene["MoveIt Planning Scene<br/>bord en schijven"]
    RViz["RViz<br/>visualisatie"]

    Gebruiker -->|"bijv. C3-D4"| Spel
    Spel -->|"doelpositie (x, y, z)"| Berekening
    Berekening -->|"doelgewrichtshoeken"| ArmPlan
    ArmPlan -->|"gewrichtshoeken plannen"| Plan
    Plan --> MoveIt
    Scene -.->|"omgeving voor botsingscontrole"| MoveIt
    MoveIt -->|"planningsresultaat"| PlanOK
    PlanOK -->|"nee"| Stop
    PlanOK -->|"ja"| ArmUit
    ArmUit --> Keuze
    Keuze -->|"ja (fysieke service)"| Servo
    Servo -->|"alleen doelhoeken"| Driver
    Driver --> Robot
    Keuze -->|"nee (simulatiepad)"| Exec
    Exec -->|"volledig gepland traject"| Sim
    Robot -.->|"gewrichtstoestand"| Toestand
    Sim -.->|"gewrichtstoestand"| Toestand
    Toestand -.->|"actuele gewrichtshoeken"| Berekening
    Spel <-->|"/get_planning_scene en<br/>/apply_planning_scene"| Scene
    Scene -.-> RViz
    Toestand -.-> RViz
```

### Hoe lees je het schema?

- **Volle pijlen (`→`):** volgorde van opdrachten en stuurgegevens (van boven naar beneden).
- **Stippellijnen (`⇢`):** terugkoppeling en contextinformatie (actuele gewrichtshoeken, planning scene, RViz-weergave).
- **De twee `Arm`-blokken** zijn opeenvolgende stappen binnen dezelfde Python-klasse, geen losse parallelle processen.

### De vier fasen van een beweging

1. **Berekenen (eigen IK):** Het script vertaalt het doelvak naar `(x, y, z)` en berekent via de eigen inverse kinematica en limietcontroles de doelgewrichtshoeken.
2. **Plannen (MoveIt):** Het script vraagt via `/xarm_joint_plan` aan MoveIt om een traject naar die hoeken te plannen. *(Uitzondering: tijdens de initiële beweging omhoog bestaat een codepad dat deze planningsaanvraag overslaat.)*
3. **Uitvoeringsweg kiezen:** Na een geslaagde planning kijkt het script niet naar een expliciete modusvlag, maar naar **of de service `/xarm/set_servo_angle` beschikbaar is**:
   - **Beschikbaar (fysieke robot):** Het script stuurt de **doelgewrichtshoeken rechtstreeks** via `/xarm/set_servo_angle` naar de xArm-driver — **niet** het door MoveIt berekende traject.
   - **Niet beschikbaar (simulatie):** Het script voert via `/xarm_exec_plan` het door MoveIt geplande traject uit.
4. **Terugkoppeling & visualisatie:** De actuele gewrichtshoeken komen terug via `/xarm/joint_states` (of `/joint_states`) voor zowel RViz als de volgende berekening.

> **Waarschuwing (veiligheid fysieke robot):**
> Omdat het directe pad (`/xarm/set_servo_angle`) alleen de **eindhoeken** doorstuurt, is er geen garantie dat de fysieke xArm7 hetzelfde botsingsvrije traject volgt dat MoveIt zojuist heeft gevalideerd. Zie ook [feedback.md (Commentaar 4)](main/feedback.md). Test niet op de fysieke robot zonder afzonderlijke veiligheidsbeoordeling.

---

## 2. Grijper en planning scene

```mermaid
flowchart TD
    Spel["dambord_move.py<br/>pak of plaats schijf"]
    Gripper["Gripper-klasse<br/>open of sluit"]
    Direct["1. /xarm/set_gripper_position<br/>(directe service)"]
    Planner["2. /xarm_gripper_joint_plan<br/>en /xarm_gripper_exec_plan"]
    Actie["3. /xarm_gripper_traj_controller/<br/>follow_joint_trajectory"]
    Greep["Fysieke of gesimuleerde grijper"]
    Scene["MoveIt Planning Scene<br/>schijf virtueel vastmaken of loslaten"]
    RViz["RViz"]

    Spel --> Gripper
    Gripper -->|"1e keuze"| Direct
    Gripper -->|"fallback 1"| Planner
    Gripper -->|"fallback 2"| Actie
    Direct --> Greep
    Planner --> Greep
    Actie --> Greep
    Spel -->|"aparte update"| Scene
    Scene -.-> RViz
```

### Terugvalvolgorde van de grijper

De `Gripper`-klasse probeert de beschikbare ROS-interfaces altijd in deze vaste volgorde:

1. `/xarm/set_gripper_position` *(directe fysieke service)*
2. `/xarm_gripper_joint_plan` + `/xarm_gripper_exec_plan` *(MoveIt-gripperservices)*
3. `/xarm_gripper_traj_controller/follow_joint_trajectory` *(ROS 2 trajectory-action)*

Als geen van deze drie beschikbaar is, wordt de aparte grijperaansturing overgeslagen.

> **Let op (twee belangrijke aandachtspunten):**
> - **Virtueel ≠ fysiek:** Het vastmaken of loslaten van een schijf in de MoveIt Planning Scene is een **losse stap** in de software. Dat de schijf in RViz aan de grijper hangt, bewijst niet dat de echte grijper haar vasthoudt.
> - **Bekend simulatieprobleem:** Volgens [feedback.md (Commentaar 5)](main/feedback.md) rapporteerden de MoveIt-gripperservices (optie 2) bij tests in simulatie wel succes zonder zichtbare beweging, terwijl de trajectory-action (optie 3) wél werkte.

---

## 3. Opstarten van planner en scripts

| Bestand | Rol bij opstarten |
| --- | --- |
| [`entrypoint.sh`](brighten/entrypoint.sh) | Start een planner of MoveIt Servo, voor simulatie of voor de fysieke robot. |
| [`dambord_move.py`](brighten/src/dambord_move.py) | Zoekt zelf naar een actieve planner of start er een. Kan zelf ook bord en schijven in de planning scene plaatsen. |
| [`dambord_setup.py`](brighten/src/dambord_setup.py) | Bereidt de bordopstelling voor met behulp van onderdelen uit `dambord_move.py`. |

> **Waarschuwing:** `dambord_move.py` probeert automatisch verbinding te maken met een bereikbare fysieke robot en valt pas daarna terug op de offline planner. **Ga er dus niet zomaar vanuit dat het script altijd in simulatie start.**

---

## Tip: diagrammen bekijken in VS Code

Open dit bestand in VS Code en druk op `Ctrl+Shift+V` (of open **Markdown: Open Preview** via `Ctrl+Shift+P`). De Mermaid-blokken worden dan direct als interactieve blokschema's weergegeven, terwijl ze als gewone tekst bewerkbaar blijven.
