# ROS 2-begrippen voor de xArm7

Deze gids legt de belangrijkste ROS 2-begrippen uit met concrete voorbeelden uit de **`brighten`-branch**.

> **Zie ook:** [robot-architectuur.md](robot-architectuur.md) (Docker & processtructuur), [robot-aansturing.md](robot-aansturing.md) (bewegingsschema) en [robot-begrippen.md](robot-begrippen.md) (kinematica).

---

## 1. Basisbouwstenen

### ROS 2
**ROS 2** (*Robot Operating System 2*) is geen besturingssysteem, maar een communicatie- en softwareframework waarmee losse robotonderdelen (zoals een script, planner, driver en visualisatie) gegevens en opdrachten kunnen uitwisselen. In dit project draait **ROS 2 Humble** in een Docker-container.

### Node
Een **node** is een zelfstandige deelnemer in het ROS-netwerk met een duidelijke taak (bijvoorbeeld aansturen, plannen of visualiseren). Eén Python-programma kan één of meerdere nodes aanmaken.
- *Voorbeeld:* [`dambord_move.py`](brighten/src/dambord_move.py) maakt via `rclpy` een node met de naam `dambord_move` aan die gewrichtsstanden leest en services aanroept.

### Berichten en interfaces (types)
Alle gegevensuitwisseling gebruikt vastgelegde **types** die bepalen welke velden een bericht bevat.
- Zo bevat een `JointState`-bericht lijsten met gewrichtsnamen en bijbehorende posities.
- Services en actions hebben aparte types voor vraag/doel, tussentijdse feedback en antwoord.

---

## 2. Communicatiepatronen: Topic, Service en Action

ROS 2 biedt drie manieren waarop nodes met elkaar praten. Kies het juiste patroon op basis van het soort communicatie:

| Patroon | Hoe werkt het? | Wanneer gebruiken? | Voorbeeld in `brighten` |
| --- | --- | --- | --- |
| **Topic** | Doorlopende datastroom (*publisher* → *subscriber*). Zender en ontvanger hoeven elkaar niet te kennen. | Sensordata en statusupdates die continu binnenkomen. | `/xarm/joint_states` of `/joint_states` (actuele gewrichtshoeken). |
| **Service** | Eenmalige vraag met antwoord (*request* → *response*). | Korte opdrachten of gegevens opvragen/wijzigen. | `/xarm_joint_plan`, `/xarm_exec_plan`, `/apply_planning_scene`, `/xarm/set_servo_angle`. |
| **Action** | Langlopende opdracht met doel (*goal*), tussentijdse *feedback*, *result* en optie om te annuleren. | Bewegingen of taken die meerdere seconden kunnen duren. | `/xarm_gripper_traj_controller/follow_joint_trajectory` (grijpertraject). |

### Concrete voorbeelden uit `dambord_move.py`

- **Topics (subscriber):** Het script luistert naar `/xarm/joint_states` als dat topic bestaat, en valt anders terug op `/joint_states`, om steeds de actuele armstand te kennen.
- **Services (client):**
  - `/xarm_joint_plan`: vraagt de planner om een traject naar doelgewrichtshoeken.
  - `/xarm_exec_plan`: laat een eerder gepland traject uitvoeren.
  - `/get_planning_scene` en `/apply_planning_scene`: lezen of wijzigen objecten in de MoveIt-planning scene.
  - `/xarm/set_servo_angle`: stuurt doelgewrichtshoeken rechtstreeks naar de xArm-service.
  *(Let op: dit zijn de interfaces die deze toepassing gebruikt; ze zijn niet allemaal universele MoveIt-standaardnamen.)*
- **Actions (client):** Als de eerdere grijperinterfaces ontbreken, stuurt de code een trajectdoel naar `/xarm_gripper_traj_controller/follow_joint_trajectory`.

---

## 3. Ruimte, beweging en visualisatie

### TF en referentieframes
Een **frame** is een 3D-assenstelsel, bijvoorbeeld de robotbasis (`link_base`) of het middelpunt van de grijper (`link_tcp`). Een coördinaat `(x, y, z)` heeft alleen betekenis als bekend is ten opzichte van welk frame je meet.
- **TF** (*Transform*) houdt voortdurend bij hoe alle frames ten opzichte van elkaar staan en draaien. Het script kan TF gebruiken om de zelf berekende grijperpositie te vergelijken met de werkelijke transformatie.

### MoveIt en de Planning Scene
**MoveIt** is het bewegingsplanningsframework voor robotarmen. Het gebruikt het 3D-robotmodel en de **planning scene** (het virtuele overzicht van de robot en bekende objecten zoals het dambord en de schijven).

> **Let op:**
> - Een schijf koppelen of loslaten in de planning scene past alleen het **virtuele model** aan; het bewijst niet dat de echte grijper de schijf vasthoudt.
> - Plannen en uitvoeren zijn gescheiden stappen. In de huidige fysieke aansturing kan de robot rechtstreeks doelhoeken krijgen in plaats van het MoveIt-traject (zie [feedback.md](main/feedback.md)).

### Controller en `ros2_control`
- Een **controller** verwerkt stuuropdrachten voor een specifiek onderdeel (zoals armgewrichten of grijper). Een *trajectory-controller* voert bijvoorbeeld een reeks gewrichtsposities in de tijd uit.
- **`ros2_control`** vormt de abstractielaag tussen die controllers en de onderliggende hardware of simulatie. Welke controllers actief zijn hangt af van de gekozen launch.

### RViz
**RViz** is het 3D-visualisatieprogramma waarmee je de robotstand, frames, objecten in de planning scene en geplande trajecten bekijkt. Via het MoveIt-paneel in RViz kun je ook handmatig plannen en uitvoeren. RViz toont uitsluitend wat via ROS wordt gepubliceerd.

---

## 4. Projectstructuur en netwerk

### Launch-bestand
Een **launch-bestand** start en configureert meerdere samenhangende ROS-onderdelen in één keer.
- [`entrypoint.sh`](brighten/entrypoint.sh) kiest bijvoorbeeld de juiste xArm-launch voor simulatie of voor de fysieke robot.
- Het starten van een planner-launch start **niet** automatisch `dambord_move.py`; dat script start je in een aparte shell in dezelfde container.

### Package, workspace en overlay
- **Package:** een afgebakende map met ROS-code, launch-bestanden en configuratie.
- **Workspace:** een bovenliggende map waarin meerdere packages samen gebouwd worden.
- **Overlay:** een extra workspace bovenop de basisinstallatie van ROS 2 (in dit project het volume `overlay_ws` met de extra packages en tutorials). Door het juiste `setup.bash`-bestand te *sourcen* kan je shell alle packages uit de overlay vinden.

### DDS en `ROS_DOMAIN_ID`
ROS 2 gebruikt onder water doorgaans **DDS** om nodes elkaar automatisch te laten vinden en berichten uit te wisselen.
- **`ROS_DOMAIN_ID`** scheidt ROS-netwerken van elkaar: nodes moeten hetzelfde nummer gebruiken om elkaar te zien.
- In `brighten` zet Docker Compose `ROS_DOMAIN_ID=42` en `ROS_LOCALHOST_ONLY=1`. Datzelfde domein kiezen is bij aparte containers of computers op zichzelf nog niet voldoende: ook netwerk- en discovery-instellingen moeten kloppen.

---

## 5. Handige inspectiecommando's

Voer deze commando's uit in een containershell waarin de ROS-omgeving geladen (*gesourced*) is. Ze **lezen alleen de toestand uit** en starten zelf geen robotbeweging:

| Commando | Wat toont het? |
| --- | --- |
| `ros2 node list` | Alle actieve ROS-nodes. |
| `ros2 topic list` | Alle beschikbare topics. |
| `ros2 service list` | Alle beschikbare services (handig om o.a. `/xarm/set_servo_angle` te controleren). |
| `ros2 action list` | Alle beschikbare actions (zoals de grijper-trajectory-action). |
| `ros2 topic echo /joint_states` | Live berichten van de gewrichtsposities *(vervang door `/xarm/joint_states` als dat topic wordt gebruikt; stop met `Ctrl+C`)*. |
