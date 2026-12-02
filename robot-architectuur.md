# Architectuur van de xArm7-omgeving

Dit schema beschrijft de configuratie van de **branch `brighten`**, op basis
van [`docker-compose.yml`](brighten/docker-compose.yml),
[`Dockerfile`](brighten/Dockerfile) en
[`entrypoint.sh`](brighten/entrypoint.sh). Welke ROS-processen effectief
draaien, hangt af van de gekozen opstartmodus.

## Overzicht

```mermaid
flowchart LR
    Gebruiker["Gebruiker<br/>VS Code en terminal"]
    Scherm["Grafische omgeving<br/>X11 / WSLg"]
    Robot["Fysieke xArm7<br/>optioneel"]

    subgraph Host["Computer: Docker-host / WSL2"]
        Bestanden["Projectbestanden<br/>src, scene_objects,<br/>packages en tutorials"]
        Overlay["Docker-volume<br/>overlay_ws"]
        Input["Controllerapparaten<br/>/dev/input"]

        subgraph Container["Eén Compose-container: xarm7-ctl"]
            Launch["entrypoint.sh<br/>start gekozen launch"]
            App["Python-script<br/>bijv. dambord_move.py"]
            ROS["ROS 2<br/>services, topics en actions"]
            Planner["xArm planner / MoveIt<br/>indien gestart"]
            Scene["MoveIt Planning Scene"]
            Driver["xArm-driver<br/>bij fysieke modus"]
            Sim["Gesimuleerde arm en controllers<br/>bij simulatiemodus"]
            RViz["RViz<br/>visualisatie"]
        end
    end

    Gebruiker -->|"start container / opent shell"| Launch
    Gebruiker -->|"start script en geeft invoer"| App
    Bestanden <-->|"bind mounts"| App
    Bestanden -->|"scene_objects"| Scene
    Overlay <-->|"gebouwde ROS-packages"| ROS
    Input -.->|"device mount, indien gebruikt"| App
    Launch -->|"start ROS-onderdelen"| Planner
    Launch -.->|"afhankelijk van modus"| Driver
    Launch -.->|"afhankelijk van modus"| Sim
    App <-->|"ROS-berichten"| ROS
    Planner <-->|"ROS-berichten"| ROS
    Scene <--> Planner
    Driver <-->|"ROS-berichten"| ROS
    Sim <-->|"ROS-berichten"| ROS
    RViz <-->|"robotstatus en scene"| ROS
    RViz -->|"grafische uitvoer"| Scherm
    Driver <-->|"netwerkverbinding bij fysieke modus"| Robot
```

Het schema toont de planner-, driver- en simulatieonderdelen samen om hun
plaats duidelijk te maken. Dat betekent **niet** dat ze altijd allemaal
tegelijk actief zijn. De fysieke robot en de gesimuleerde arm zijn
alternatieven voor de gekozen launch. RViz is een visualisatie; het
Python-script en de ROS-onderdelen sturen de beweging aan.

## Containers en communicatie

- De Compose-configuratie definieert momenteel **één service**:
  `xarm7-ctl`. De blokken in de container zijn processen of ROS-onderdelen,
  geen afzonderlijke Compose-containers.
- Binnen die omgeving communiceren ROS 2-onderdelen via **topics, services
  en actions**. Zo vraagt het script bijvoorbeeld een planning aan en leest
  het gewrichtstoestanden. Zie het
  [bewegingsschema](robot-aansturing.md) voor de specifieke interfaces.
- De container is ingesteld met `network_mode: host` en `ipc: host`.
  De precieze betekenis van hostnetwerk hangt af van de Docker-omgeving,
  zeker bij Docker Desktop en WSL2.
- De configuratie zet `ROS_DOMAIN_ID=42` en `ROS_LOCALHOST_ONLY=1`.
  Een extra ROS-container kan daarom niet zomaar als werkend worden
  verondersteld: controleer netwerk, ROS-discovery en domeininstellingen in
  de gebruikte omgeving. Er is nu geen tweede applicatiecontainer
  gedefinieerd in Compose.
- Bij fysieke aansturing moet de xArm-driver de robotcontroller via het
  netwerk kunnen bereiken. Bij simulatie is die verbinding niet nodig.

## Bestanden en scherm

De projectmappen worden in de container gekoppeld: onder meer `src` voor de
scripts, `scene_objects` voor modellen en `packages` en `tutorials` voor
ROS-packages. Het Docker-volume `overlay_ws` bewaart de gebouwde overlay.
`/dev/input` is gekoppeld voor invoerapparaten indien gebruikt.

RViz draait in de container en gebruikt de gekoppelde grafische omgeving
voor weergave op het scherm. De Python-scripts worden doorgaans vanuit een
shell in de container gestart; het starten van de planner alleen start niet
automatisch een damzet.

De container is als `privileged` geconfigureerd en krijgt toegang tot
`/dev/input`. Dit zijn ruime toegangsrechten; het schema impliceert niet dat
ze voor elke toepassing noodzakelijk zijn.

Open de Markdown-voorvertoning in VS Code met `Ctrl+Shift+V` om het
Mermaid-schema te bekijken.
