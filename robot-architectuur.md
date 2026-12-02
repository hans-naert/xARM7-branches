# Architectuur van de xArm7-omgeving (`brighten`)

Dit document geeft een overzicht van hoe Docker, ROS 2, MoveIt, RViz en de Python-scripts samenwerken in de **`brighten`-branch**, op basis van [`docker-compose.yml`](brighten/docker-compose.yml), [`Dockerfile`](brighten/Dockerfile) en [`entrypoint.sh`](brighten/entrypoint.sh).

> **Zie ook:**
> - [robot-aansturing.md](robot-aansturing.md) voor de exacte ROS-services en bewegingsstroom in `dambord_move.py`.
> - [ros-begrippen.md](ros-begrippen.md) voor uitleg over ROS 2, DDS, workspaces en overlays.

---

## 1. Overzichtsschema

```mermaid
flowchart LR
    Gebruiker["Gebruiker<br/>VS Code en terminal"]
    Scherm["Grafische omgeving<br/>X11 / WSLg"]
    Robot["Fysieke xArm7<br/>(optioneel)"]

    subgraph Host["Hostcomputer (Docker-host / WSL2)"]
        Bestanden["Projectmappen<br/>src, scene_objects,<br/>packages, tutorials"]
        Overlay["Docker-volume<br/>overlay_ws"]
        Input["Controllerapparaten<br/>/dev/input"]

        subgraph Container["Eén Compose-container: xarm7-ctl"]
            Launch["entrypoint.sh<br/>start gekozen launch"]
            App["Python-script<br/>bijv. dambord_move.py"]
            ROS["ROS 2-communicatie<br/>topics, services, actions"]
            Planner["xArm planner / MoveIt<br/>(indien gestart)"]
            Scene["MoveIt Planning Scene"]
            Driver["xArm-driver<br/>(alleen fysieke modus)"]
            Sim["Gesimuleerde arm & controllers<br/>(alleen simulatiemodus)"]
            RViz["RViz<br/>visualisatie"]
        end
    end

    Gebruiker -->|"start container / shell"| Launch
    Gebruiker -->|"start script & invoer"| App
    Bestanden <-->|"bind mounts"| App
    Bestanden -->|"3D-modellen (STL)"| Scene
    Overlay <-->|"gebouwde ROS-packages"| ROS
    Input -.->|"device mount, indien gebruikt"| App
    Launch -->|"start ROS-nodes"| Planner
    Launch -.->|"fysieke modus"| Driver
    Launch -.->|"simulatiemodus"| Sim
    App <-->|"ROS-berichten"| ROS
    Planner <-->|"ROS-berichten"| ROS
    Scene <--> Planner
    Driver <-->|"ROS-berichten"| ROS
    Sim <-->|"ROS-berichten"| ROS
    RViz <-->|"robotstatus & scene"| ROS
    RViz -->|"grafische uitvoer"| Scherm
    Driver <-->|"netwerk (fysieke modus)"| Robot
```

### Hoe lees je dit schema?

- **Eén container, meerdere processen:** Docker Compose definieert maar **één service** (`xarm7-ctl`). Alle blokken binnen het kader `Eén Compose-container: xarm7-ctl` zijn dus processen of ROS-nodes binnen dezelfde container, geen aparte containers.
- **Simulatie en fysieke robot zijn alternatieven:** Ze staan samen in het schema om hun plek te tonen, maar draaien niet tegelijk. Welke onderdelen actief zijn hangt af van de gekozen opstartmodus in `entrypoint.sh`.
- **RViz visualiseert alleen de toestand:** Het Python-script en de ROS-onderdelen sturen de bewegingen aan; RViz toont wat er via ROS wordt gepubliceerd.

---

## 2. Belangrijke Docker- en ROS-instellingen

| Instelling | Waarde | Betekenis & aandachtspunt |
| --- | --- | --- |
| **Compose-service** | `xarm7-ctl` | De enige gedefinieerde applicatiecontainer in `docker-compose.yml`. |
| **Netwerk & IPC** | `network_mode: host`, `ipc: host` | Deelt de netwerk- en IPC-laag van de Docker-host. Let op: bij Docker Desktop op Windows/WSL2 gedraagt hostnetwerk zich anders dan op native Linux. |
| **ROS-domein** | `ROS_DOMAIN_ID=42` | Scheidt deze ROS 2-omgeving van andere ROS-netwerken op hetzelfde systeem. |
| **Lokale ontdekking** | `ROS_LOCALHOST_ONLY=1` | Beperkt ROS-discovery tot localhost. Een eventuele tweede ROS-container kan dus niet zonder controle van netwerk, discovery en domeininstellingen met deze container communiceren. |
| **Netwerk naar xArm7** | Robot-IP *(alleen fysiek)* | In fysieke modus moet de `xArm-driver` de robotcontroller over het netwerk kunnen bereiken. Voor simulatie is dit niet nodig. |
| **Rechten** | `privileged: true` + `/dev/input` | Geeft ruime hosttoegang (o.a. voor invoerapparaten zoals controllers). Dit is de huidige configuratie, niet per se vereist voor elk scenario. |

---

## 3. Gekoppelde mappen, volumes en scherm

| Koppeling | Type | Doel |
| --- | --- | --- |
| `src` | Bind mount | Bevat de Python-scripts (zoals `dambord_move.py`), direct bewerkbaar vanaf de host. |
| `scene_objects` | Bind mount | Bevat 3D-modellen (STL) voor onder meer het dambord en de schijven. |
| `packages` en `tutorials` | Bind mount | Extra ROS-packages en voorbeeldmateriaal. |
| `overlay_ws` | Docker-volume | Bewaart de gecompileerde ROS-overlay zodat packages niet telkens opnieuw gebouwd hoeven te worden. |
| `/dev/input` | Device mount | Stelt aangesloten controllers/invoerapparaten beschikbaar in de container. |
| X11 / WSLg | Grafische koppeling | Zorgt dat het RViz-venster vanuit de container op je computerscherm verschijnt. |

---

## 4. Typische werkwijze bij het opstarten

1. Start de container met de gewenste modus (bijvoorbeeld de planner in simulatie via `docker compose run --rm xarm7-ctl planner`).
2. Open een aparte shell in dezelfde container om het Python-script (zoals `dambord_move.py`) handmatig te starten.

> **Let op:** Het opstarten van de planner alleen start nog **geen** dambordscript en voert dus nog geen damzetten uit.

*(Tip: druk op `Ctrl+Shift+V` in VS Code om het Mermaid-diagram in Markdown Preview te bekijken.)*
