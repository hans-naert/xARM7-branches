# Overzicht van de branches

Dit document vergelijkt de vijf lokale Git-submodules op basis van hun ingecheckte commits op **2 december 2026**. Zo zie je in één oogopslag welke functionaliteit in welke branch zit en waar de branches uiteenlopen.

> **Zie ook:** [merge.md](merge.md) voor het stappenplan om deze branches samen te voegen, en [feedback.md](main/feedback.md) voor de code-reviewfeedback.

## Sneloverzicht

| Branch | Commit | Belangrijkste focus |
| --- | --- | --- |
| [`main`](main/) | `93990b5` | Basisomgeving voor ROS 2 / MoveIt, voorbeeldscripts, eerste bordscripts en `feedback.md`. |
| [`brighten`](brighten/) | `cb5fd7e` | Dambordopstelling, gesimuleerde zetten en aansturing van fysieke robot en grijper. |
| [`keano`](keano/) | `2e06f65` | Gecombineerd dambord- en bewegingsscript (`volledig_bord_2.py`), inclusief grijperwerk. |
| [`Senne`](Senne/) | `c5e7581` | Dambordscripts, aparte bordconfiguratie en experimenten met toetsenbord- en robotaansturing. |
| [`Xbox-controller-integratie`](Xbox-controller-integratie/) | `6728fa0` | Bouwt verder op `keano` met een Xbox-controllerscript en `volledig_bord_3.py` (met minimax-AI). |

> **Let op:** De branches zijn uiteengelopen. Geen van de vier featurebranches bevat de nieuwste commit van `main` (`93990b5`, *"Feedback added to the repo"*). De wijzigingen hieronder zijn telkens vergeleken met de gemeenschappelijke voorouder met `main`.

## Samenhang tussen de branches

```mermaid
flowchart LR
    Main["main<br/>basis + eerste bordscripts + feedback.md"]
    Keano["keano<br/>+ volledig_bord_2.py"]
    Xbox["Xbox-controller-integratie<br/>+ volledig_bord_3.py + xbox_ctrl.py"]
    Brighten["brighten<br/>+ dambord_move.py + tutorials"]
    Senne["Senne<br/>+ dambord_config.py + toetsenbordscripts"]

    Main -->|"3 latere commits"| Keano
    Keano -->|"vervolgcommits"| Xbox
    Main -.->|"afgesplitst"| Brighten
    Main -.->|"afgesplitst"| Senne
    Brighten <-.->|"delen eerdere bordscripts<br/>(kans op mergeconflicten)"| Senne
```

## Detail per branch

### `main`

De basisbranch bevat de Docker-omgeving voor **ROS 2 Humble**, **MoveIt-planner** en **MoveIt Servo**, met opstartopties voor zowel simulatie als de fysieke robot. De [`README.md`](main/README.md) documenteert de installatie en de oorspronkelijke voorbeeldscripts (`keypad_ctrl.py`, `simple_move.py` en `spawn_cube.py`).

De voorlaatste commit (`354bd5d`, *"Keano"*) voegde onder meer toe:

- [`opbouw.py`](main/src/opbouw.py): plaatst een dambord en schijven in de MoveIt-planning scene.
- [`dammen1.py`](main/src/dammen1.py) en [`dammen_continue.py`](main/src/dammen_continue.py): verplaatsen schijven.
- [`volledig_bord_1.py`](main/src/volledig_bord_1.py): combineert scene-opbouw en bewegingen, samen met het STL-model van het bord.
- Een wijziging in Docker Compose voor het scherm (`:1` naar `:0`).

Commit `354bd5d` zit ook in de geschiedenis van `keano`, maar `keano` heeft drie nieuwere commits die nog niet in `main` staan. De laatste commit op `main` (`93990b5`) voegt [`feedback.md`](main/feedback.md) toe.

### `brighten`

- Voegt [`dambord_move.py`](brighten/src/dambord_move.py) toe met damzetten, grijperlogica en ondersteuning voor zowel ROS-simulatie als een fysieke xArm7.
- Voegt scripts toe voor bordopstelling, een MoveIt-bordnode en pick-simulaties, plus STL-modellen voor het bord en de schijven (cilinders).
- Werkt de Docker-configuratie bij en voegt [pick-and-place-documentatie](brighten/doc/A01_pick_place_tutorials.md) toe.
- Verwijdert `src/spawn_cube.py` ten opzichte van de gemeenschappelijke voorouder.

> Zie ook [damspel-logica.md](damspel-logica.md), [robot-aansturing.md](robot-aansturing.md) en [robot-architectuur.md](robot-architectuur.md), die allemaal de `brighten`-branch als vertrekpunt nemen.

### `keano`

- Voegt drie commits toe bovenop `354bd5d`, waaronder het ingevulde [`volledig_bord_2.py`](keano/src/volledig_bord_2.py) met gecombineerde scene-opbouw, bewegingsplanning en grijperfunctionaliteit.
- Past `entrypoint.sh` aan en voegt een back-upbestand `entrypoint.sh.bak` toe.

### `Senne`

- Voegt dambordscripts, bewegingsscripts en bord-STL-bestanden toe, plus een aparte [bordconfiguratie](Senne/src/dambord_config.py).
- Voegt experimenten toe voor toetsenbord- en robotaansturing: [`ros_key.py`](Senne/src/ros_key.py), [`ros_move.py`](Senne/src/ros_move.py), [`keyboard.py`](Senne/src/keyboard.py) en aanpassingen aan `keypad_ctrl.py`.
- Deelt eerdere bord- en tutorialcode met `brighten`, maar beide branches hebben inmiddels uiteenlopende versies van meerdere scripts.
- Verwijdert `src/spawn_cube.py` ten opzichte van de gemeenschappelijke voorouder.

### `Xbox-controller-integratie`

- Bevat de `keano`-commit `2e06f65` en werkt [`volledig_bord_2.py`](Xbox-controller-integratie/src/volledig_bord_2.py) verder bij.
- Voegt [`volledig_bord_3.py`](Xbox-controller-integratie/src/volledig_bord_3.py) toe (inclusief minimax-AI; zie [minimax.md](minimax.md)).
- Voegt het ROS-controllerscript [`xbox_ctrl.py`](Xbox-controller-integratie/src/xbox_ctrl.py) toe. Volgens het commitbericht is de controller nog niet volledig geïntegreerd.

## Belangrijke aandachtspunten

- **Momentopname:** Dit overzicht beschrijft de lokaal ingecheckte commits, niet noodzakelijk nieuwere commits op GitHub of niet-gecommitte wijzigingen.
- **Alleen code-inspectie:** De vergelijking is gebaseerd op broncode en commitgeschiedenis; simulaties en fysieke robothardware zijn hiervoor niet uitgevoerd.
- **Git-submodules:** Elke van de vijf mappen is een aparte Git-submodule. De bovenliggende map legt één specifieke commit per submodule vast en volgt nieuwe branchcommits niet automatisch.
- **Lokale integratiemap:** De extra map `integration-branch/` is geen submodule uit `.gitmodules`, maar een afzonderlijke lokale checkout van de integratiebranch (zie [merge.md](merge.md)).
