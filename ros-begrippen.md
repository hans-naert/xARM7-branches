# ROS 2-begrippen voor de xArm7

Dit document legt de belangrijkste begrippen uit aan de hand van de
**`brighten`-branch**. Zie ook het
[architectuurschema](robot-architectuur.md) en het
[bewegingsschema](robot-aansturing.md).

## ROS 2

**ROS 2** is een framework waarmee onderdelen van een robottoepassing
gegevens en opdrachten kunnen uitwisselen. Het is geen besturingssysteem
voor de robot. In dit project draait ROS 2 Humble in een Docker-container.

## Node

Een **node** is een deelnemer aan het ROS-netwerk, bijvoorbeeld voor
besturing, planning of visualisatie. Eén programma kan een of meerdere nodes
bevatten.

In [`dambord_move.py`](brighten/src/dambord_move.py) maakt `rclpy` een node
met de naam `dambord_move` aan. Die node gebruikt onder meer services en
ontvangt gewrichtstoestanden.

## Topic, publisher en subscriber

Een **topic** is een kanaal voor een stroom berichten. Een **publisher**
publiceert berichten; een **subscriber** ontvangt berichten van een topic.
Verzender en ontvanger hoeven elkaar niet rechtstreeks aan te spreken.

Voorbeeld: het bewegingsscript leest de gewrichtshoeken via
`/xarm/joint_states` als dat topic beschikbaar is, anders via
`/joint_states`. De berichten bevatten onder meer namen en posities van
gewrichten. De scriptlogica gebruikt die gegevens om de huidige armstand
te bepalen.

## Service, request en response

Een **service** is geschikt voor een vraag met een antwoord. Een client
stuurt een **request** en krijgt een **response** terug van de service.

Voorbeelden in het script:

- `/xarm_joint_plan`: vraag een planning naar doelgewrichtshoeken.
- `/xarm_exec_plan`: vraag de uitvoering van een gepland traject.
- `/get_planning_scene` en `/apply_planning_scene`: lees of wijzig de
  MoveIt-planning scene.
- `/xarm/set_servo_angle`: stuur doelgewrichtshoeken naar de xArm-service.

Deze namen zijn interfaces die deze toepassing gebruikt; het zijn niet
allemaal algemene standaardservices van MoveIt.

## Action

Een **action** is bedoeld voor opdrachten die langer kunnen duren. Een
client stuurt een doel (*goal*); de server kan feedback en uiteindelijk
een resultaat teruggeven. Een action kan ook annulering ondersteunen.

De code kan bijvoorbeeld de action
`/xarm_gripper_traj_controller/follow_joint_trajectory` gebruiken om een
traject voor de grijper te vragen, als de eerder gekozen
gripperinterfaces niet beschikbaar zijn.

## ROS-berichten en interfaces

Topics, services en actions gebruiken gedefinieerde **types**. Een type
bepaalt welke gegevens een bericht bevat en hoe die worden uitgewisseld.
Een `JointState`-bericht bevat bijvoorbeeld lijsten met gewrichtsnamen en
toestanden. Een service heeft afzonderlijke types voor request en response.

## TF en referentieframes

Een **frame** is een assenstelsel, bijvoorbeeld de robotbasis of het
grijperpunt. Een positie `(x, y, z)` is pas duidelijk als bekend is ten
opzichte van welk frame ze geldt.

**TF** houdt transformaties tussen frames bij. In het script staan
bijvoorbeeld `link_base` als basisframe en `link_tcp` als grijperframe.
De code kan TF gebruiken om de berekende grijperpositie te vergelijken
met een beschikbare transformatie.

## MoveIt en planning scene

**MoveIt** ondersteunt onder meer bewegingsplanning voor robotarmen. Een
planner gebruikt het robotmodel en de **planning scene**: het beeld van de
robot en de bekende objecten in de omgeving.

In deze toepassing worden het dambord en de schijven in de planning scene
bijgehouden. Een schijf kan daarin aan de grijper worden gekoppeld of
losgelaten. Dat is een wijziging in het model: het bevestigt niet op zichzelf
dat een fysieke schijf werkelijk vastzit.

Een planning en de uitvoering ervan zijn afzonderlijke stappen. Zoals
beschreven in [feedback.md](main/feedback.md), kan de huidige fysieke
aansturing doelhoeken rechtstreeks naar de robot sturen in plaats van het
door MoveIt geplande traject te volgen.

## Controller en ros2_control

Een **controller** verwerkt opdrachten voor een bepaald onderdeel, zoals
armgewrichten of een grijper. Een trajectory-controller kan bijvoorbeeld
een traject met gewrichtsposities ontvangen.

**ros2_control** is een ROS-framework voor de koppeling tussen controllers
en hardware- of simulatieinterfaces. Welke controllers en interfaces
daadwerkelijk actief zijn, hangt af van de gebruikte launch en configuratie.

## RViz

**RViz** is een grafische toepassing om onder meer de robotstand, frames,
objecten en plannen te bekijken. Via de MoveIt-interface in RViz kan een
gebruiker ook plannings- en uitvoeringsopdrachten geven. Wat in RViz
zichtbaar is, hangt af van de informatie die ROS ontvangt en publiceert.

## Launch-bestand

Een **launch-bestand** start en configureert samenhangende ROS-onderdelen.
De [`entrypoint.sh`](brighten/entrypoint.sh) kiest bijvoorbeeld een xArm
planner-launch voor simulatie of voor een fysieke robot.

Een launch van de planner start niet automatisch het dambordscript: dat
script kan vanuit een aparte shell in dezelfde container worden gestart.

## Package, workspace en overlay

Een **ROS-package** groepeert code, configuratie en andere bestanden. Een
**workspace** bevat packages die samen gebouwd kunnen worden. In dit
project worden extra packages en tutorials in een overlay-workspace
gebouwd.

Een **overlay** voegt gebouwde packages toe bovenop een bestaande
ROS-omgeving. Door de juiste `setup.bash`-bestanden te *sourcen* kan een
shell die packages en hun omgeving vinden.

## DDS en ROS-domein

ROS 2 gebruikt een communicatielaag om nodes te laten ontdekken en gegevens
uit te wisselen. Een veelgebruikte implementatiefamilie is **DDS**.
`ROS_DOMAIN_ID` helpt ROS-omgevingen van elkaar te scheiden: nodes moeten
normaal hetzelfde domein gebruiken om elkaar te ontdekken.

De Compose-configuratie van `brighten` stelt `ROS_DOMAIN_ID=42` en
`ROS_LOCALHOST_ONLY=1` in. Hetzelfde domein kiezen is op zichzelf niet
genoeg om communicatie tussen verschillende containers of computers te
garanderen: netwerkconfiguratie en discovery moeten ook kloppen.

## Handige observatiecommando's

Voer deze commando's uit in een shell waarin de ROS-omgeving geladen is:

```bash
ros2 node list
ros2 topic list
ros2 service list
ros2 action list
ros2 topic echo /joint_states
```

Ze tonen respectievelijk nodes, topics, services, actions en ontvangen
gewrichtstoestanden. Als dit project `/xarm/joint_states` gebruikt, vervang
dan in het laatste commando de topicnaam. Stop `ros2 topic echo` met
`Ctrl+C`. Deze commando's tonen de toestand; ze starten zelf geen beweging.
