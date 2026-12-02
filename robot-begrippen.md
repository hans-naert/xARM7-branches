# Begrippen bij de robotaansturing

Deze begrippenlijst legt de wiskundige en roboticatermen uit die voorkomen in [`brighten/src/dambord_move.py`](brighten/src/dambord_move.py) en het [bewegingsschema](robot-aansturing.md).

> **Zie ook:** [robot-aansturing.md](robot-aansturing.md) voor het volledige blokschema en [ros-begrippen.md](ros-begrippen.md) voor de ROS 2-termen.

*(De getallen en voorbeelden hieronder dienen uitsluitend als uitleg, niet als instellingen voor de fysieke robot.)*

---

## Sneloverzicht

| Begrip | In één zin |
| --- | --- |
| **Pose** | Positie `(x, y, z)` én oriëntatie (draaiing) van de grijper samen. |
| **Gewrichtshoeken (`q`)** | De 7 hoeken van de xArm7-gewrichten, uitgedrukt in radialen. |
| **Quaternion** | Voorstelling van een 3D-oriëntatie met 4 getallen `(x, y, z, w)`. |
| **FK** (Voorwaartse kinematica) | Rekent van **7 gewrichtshoeken → grijperpose**. |
| **IK** (Inverse kinematica) | Rekent terug van **gewenste grijperpose → 7 gewrichtshoeken**. |
| **Jacobiaan** | 6 × 7-matrix die aangeeft hoe kleine hoekveranderingen de grijperpose verplaatsen/draaien. |
| **Damped least squares** | Iteratieve rekenmethode om IK stabiel op te lossen, ook bij lastige armstanden. |
| **MoveIt** | Software die een botsingsvrij traject plant van de beginstand naar het doel. |

---

## 1. Positie, oriëntatie en pose

- **Positie:** Waar de grijper zich bevindt, uitgedrukt als `(x, y, z)` in meter ten opzichte van de robotbasis.
- **Oriëntatie:** Hoe de grijper in de ruimte gedraaid is.
- **Pose:** De combinatie van **positie + oriëntatie**.

Om een damschijf netjes op te pakken moet de grijper niet alleen boven het juiste vakje hangen (positie), maar ook in de juiste richting naar beneden wijzen (oriëntatie).

---

## 2. Gewrichtshoeken (`q`)

De xArm7 heeft **zeven bewegende gewrichten**. Hun hoeken staan samen in een vector `q`:

```text
q = [q1, q2, q3, q4, q5, q6, q7]
```

In de kinematicaberekeningen staan deze hoeken in **radialen**:

| Radialen | Graden |
| --- | --- |
| `0` | `0°` |
| `π / 2` (≈ 1,57) | `90°` |
| `π` (≈ 3,14) | `180°` |

> **Let op:** De variabele `q` met 7 gewrichtshoeken is **geen quaternion**, ook al wordt voor quaternions in de literatuur vaak dezelfde letter gebruikt.

---

## 3. Quaternion (en rotatiematrix `R_OMLAAG`)

Een **quaternion** beschrijft een 3D-oriëntatie met vier getallen — in ROS doorgaans in de volgorde `(x, y, z, w)`. Voor een geldige rotatie is de quaternion genormaliseerd (`x² + y² + z² + w² = 1`).

Enkele herkenbare voorbeelden:
- `(0, 0, 0, 1)` → geen rotatie.
- `(1, 0, 0, 0)` → rotatie van `180°` rond de X-as.
- Alle tekens omkeren (bijvoorbeeld `(-x, -y, -z, -w)`) beschrijft precies dezelfde oriëntatie.

**In de code:** `dambord_move.py` rekent niet rechtstreeks met een quaternionvariabele, maar met de **rotatiematrix** `R_OMLAAG` voor de neerwaartse stand van de grijper. Het commentaar bij `R_OMLAAG` vermeldt ter referentie de bijbehorende quaternion `(1, 0, 0, 0)`. Of dat daadwerkelijk "recht naar beneden" betekent, hangt altijd af van de gedefinieerde assen en referentieframes.

---

## 4. Voorwaartse (FK) vs. inverse kinematica (IK)

```mermaid
flowchart LR
    Q["7 gewrichtshoeken<br/>q = [q1 ... q7]"]
    Pose["Grijperpose<br/>positie (x, y, z) + oriëntatie"]

    Q -->|"FK: fk(q)<br/>eenduidige berekening"| Pose
    Pose -->|"IK: ik / _ik_dls<br/>iteratief zoeken (meerdere oplossingen mogelijk)"| Q
```

### Voorwaartse kinematica (FK)

Beantwoordt de vraag: *"Als ik de 7 gewrichtshoeken ken, waar staat de grijper dan en hoe is die gedraaid?"*

- De functie `fk(q)` combineert het geometrische model van de xArm7 met `q`.
- Ze geeft een **transformatiematrix** terug voor het grijperpunt (en de tussenliggende gewrichtsframes), waarin positie en oriëntatie samen vervat zitten.

### Inverse kinematica (IK)

Beantwoordt de omgekeerde vraag: *"Welke 7 gewrichtshoeken brengen de grijper naar de gewenste pose?"*

- Doordat de arm **7 gewrichten** heeft (één extra vrijheidsgraad ten opzichte van 6D-ruimte), kunnen **meerdere armstanden** dezelfde grijperpose opleveren.
- Sommige doelposes zijn onbereikbaar of schenden gewrichtslimieten.
- **In de code:** `_ik_dls` berekent de klaarstand; `ik` wordt gebruikt voor de overige bewegingen. Beide vertrekken vanuit een beginstand en werken iteratief met behulp van de Jacobiaan.

> **Let op:** IK berekent alleen een mogelijke **eindstand**, nog geen veilig of botsingsvrij pad om daar te komen.

---

## 5. De Jacobiaan

De **Jacobiaan** is een matrix die beschrijft hoe een hele kleine verandering in elk gewricht de positie en draaiing van de grijper beïnvloedt. Voor de xArm7 heeft deze matrix **6 rijen en 7 kolommen**:

- **7 kolommen:** één kolom per gewricht (`q1` t/m `q7`).
- **Rijen 1 t/m 3:** effect op de lineaire beweging langs de X-, Y- en Z-as van het grijperpunt.
- **Rijen 4 t/m 6:** effect op de hoeksnelheid rond de X-, Y- en Z-as *(let op: dit zijn geen gewone afgeleiden van roll, pitch en yaw)*.

Omdat de invloed van elk gewricht afhangt van hoe de arm op dat moment gebogen staat, wordt de Jacobiaan bij elke iteratie van de IK-lus opnieuw berekend.

---

## 6. Damped least squares (DLS)

De IK-functies gebruiken **damped least squares** om stap voor stap naar de doelpose toe te rekenen:

1. **Vergelijk** de huidige berekende grijperpose met de gewenste doelpose (bereken de fout).
2. **Bereken een hoekaanpassing** via de Jacobiaan met een **dempingsfactor**. Die demping voorkomt extreem grote, onstabiele sprongen wanneer de arm zich in een lastige stand (bijna-singulariteit) bevindt.
3. **Begrens** de stapgrootte en houd elke hoek binnen de toegestane gewrichtslimieten.
4. **Herhaal** totdat de fout klein genoeg is of het maximumaantal iteraties is bereikt.

DLS maakt de berekening robuuster, maar garandeert niet dat elke doelpose bereikbaar of elke beweging veilig is.

---

## 7. MoveIt en trajectplanning

Waar IK alleen de **eindstand** berekent, plant **MoveIt** het volledige **traject** van beginstand naar doelstand — rekening houdend met het robotmodel en de bekende obstakels in de **planning scene** (zoals het dambord en de schijven).

> **Waarschuwing:** Een geslaagde MoveIt-planning beschermt de fysieke robot alleen als die robot ook echt dat geplande traject uitvoert. In de huidige `brighten`-code kan de fysieke robot rechtstreeks de doelhoeken ontvangen via `/xarm/set_servo_angle`. Zie [robot-aansturing.md](robot-aansturing.md) en [feedback.md](main/feedback.md).
