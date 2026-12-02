# Minimax-AI bij het damspel (`Xbox-controller-integratie`)

**Minimax** is een zoekalgoritme waarmee de computer een goede damzet kiest door meerdere zetten vooruit te denken — inclusief de best mogelijke reacties van de tegenstander.

In dit project staat deze AI in de klasse `Agent` in [`Xbox-controller-integratie/src/volledig_bord_3.py`](Xbox-controller-integratie/src/volledig_bord_3.py).

> **Zie ook:**
> - [damspel-logica.md](damspel-logica.md) voor de (aparte) bord- en zetlogica uit de `brighten`-branch.
> - [robot-aansturing.md](robot-aansturing.md) voor hoe de robotarm bewegingen plant en uitvoert.

---

## 1. Het kernidee: MAX tegen MIN

Het algoritme bouwt een **spelboom** van mogelijke bordstanden op en vraagt zich bij elke stap af: *"Wat is de sterkste reactie van de tegenstander als ik deze zet speel?"*

Elke bordstand krijgt een getal (score). In deze implementatie werkt de verdeling als volgt:

| Speler | Rol | Doel | Gunstige score |
| --- | --- | --- | --- |
| **Zwart** | **MAX** | Kiest de zet met de **hoogste** score | Positief (`> 0`) |
| **Wit** | **MIN** | Kiest de zet met de **laagste** score | Negatief (`< 0`) |

De AI kan zowel voor zwart als voor wit een zet zoeken. Het algoritme gaat ervan uit dat beide spelers telkens de sterkste zet binnen de onderzochte diepte kiezen.

---

## 2. Concreet voorbeeld

Stel dat **zwart** (MAX) aan zet is en kan kiezen tussen **Zet A** en **Zet B**. Daarna mag **wit** (MIN) reageren:

```mermaid
flowchart TD
    Z["Zwart (MAX)<br/>kiest hoogste waarde → kiest Zet B (2)"]
    A["Na Zet A: Wit (MIN)<br/>kiest laagste waarde → 1"]
    B["Na Zet B: Wit (MIN)<br/>kiest laagste waarde → 2"]
    A1["Score 3"]
    A2["Score 1"]
    B1["Score 2"]
    B2["Score 4"]

    Z --> A
    Z --> B
    A --> A1
    A --> A2
    B --> B1
    B --> B2
```

**Stap voor stap terugrekenen vanaf de eindstanden:**

1. Speelt zwart **Zet A**, dan kiest wit de laagste score van `{3, 1}` → **1**.
2. Speelt zwart **Zet B**, dan kiest wit de laagste score van `{2, 4}` → **2**.
3. Zwart vergelijkt die twee gegarandeerde uitkomsten (`1` vs. `2`) en kiest **Zet B**, omdat dat bij het beste tegenspel van wit de hoogste score (`2`) oplevert.

---

## 3. Zoekdiepte en bordbeoordeling (`evaluate_board`)

### Zoekdiepte

De **zoekdiepte** bepaalt hoeveel afzonderlijke zetten (halve zetten) het algoritme vooruitkijkt.
- De standaardwaarde in de code is **`3`** (maximaal 3 opeenvolgende zetten vooruit, of minder als de partij eerder eindigt).
- Een grotere diepte onderzoekt meer vervolgstanden, maar kost snel veel meer rekentijd en garandeert niet in elke positie automatisch een betere zet.

### Scorefunctie (`evaluate_board`)

Aan het einde van elke tak geeft `evaluate_board` een schatting van hoe goed de bordstand is. Zwarte stukken tellen **positief** mee, witte stukken **negatief**:

| Situatie / stuk | Scorebijdrage |
| --- | --- |
| Overwinning voor zwart | `+100.000` |
| Overwinning voor wit | `-100.000` |
| Partij geëindigd zonder winnaar | `0` |
| Gewone schijf | Basiswaarde `100` + positiewaarde |
| Dam | Basiswaarde `300` |

> **Let op:** Dit zijn hulppunten voor de AI om stellingen te vergelijken, geen officiële spelpunten. De gekozen zet is de beste volgens deze scorefunctie en zoekdiepte, niet gegarandeerd de objectief perfecte zet.

---

## 4. Alpha-beta pruning (sneller zoeken)

Een volledige spelboom groeit razendsnel. **Alpha-beta pruning** versnelt minimax door takken over te slaan zodra vaststaat dat ze het uiteindelijke resultaat niet meer kunnen verbeteren:

- **`alpha`** onthoudt de beste (hoogste) score die **MAX** tot nu toe al zeker kan halen.
- **`beta`** onthoudt de beste (laagste) score die **MIN** tot nu toe al zeker kan afdwingen.

Zodra een tak voor de tegenstander aantoonbaar slechter uitpakt dan een eerder gevonden alternatief, hoeft de rest van die tak niet meer onderzocht te worden.

- **Uitkomst:** Exact dezelfde minimaxscore als zonder pruning.
- **Snelheid:** Vaak veel minder bordstanden te berekenen (hoeveel tijdswinst hangt sterk af van de volgorde waarin zetten worden bekeken).

---

## 5. Van AI-keuze naar robotbeweging

```mermaid
flowchart TD
    Bord["Huidige bordstand"]
    Regels["pydraughts<br/>bepaalt alle legale zetten"]
    Zoek["Agent<br/>minimax + alpha-beta pruning"]
    Score["evaluate_board<br/>beoordeelt eindstanden"]
    Zet["Gekozen zet<br/>(begin- en eindvak)"]
    Game["CheckerGame<br/>past zet toe op bordstand"]
    Robot["Arm<br/>voert beweging uit in scene of fysiek"]

    Bord --> Regels --> Zoek
    Zoek <--> Score
    Zoek --> Zet --> Game --> Robot
```

- **Spelregels:** `CheckerGame` gebruikt de bibliotheek **`pydraughts`** (variant `international` voor een 10 × 10-bord) om de bordstand en alle geldige zetten bij te houden.
- **Tijdelijk uitproberen:** Tijdens het zoeken past `minimax` elke kandidaatzet tijdelijk toe met `push` en draait die direct weer terug met `pop`.
- **Uitvoeren:** Pas wanneer de beste zet gekozen is, past `CheckerGame` die definitief toe en geeft de beweging door aan de arm.

> **Let op (`execute_move`):** Uit de gekozen zet geeft de code alleen het **begin- en eindvak** door aan `execute_move`, dat vervolgens de eerste geldige zet met die twee eindpunten kiest. Als er meerdere geldige meerslagen bestaan met hetzelfde begin- en eindvak maar een ander tussenpad, kan dat tot een verkeerde slagkeuze leiden en verdient dit extra controle. De volledige integratie en fysieke uitvoering zijn hiervoor niet getest.

---

## 6. Niet verwarren: Minimax vs. MoveIt

| Onderdeel | Beantwoordt de vraag | Verantwoordelijkheid |
| --- | --- | --- |
| **Minimax (`Agent`)** | *Welke damzet spelen we?* | Strategische zetkeuze op basis van bordstand en spelregels. |
| **MoveIt / robotaansturing** | *Hoe beweegt de robotarm?* | Trajectplanning, botsingsvermijding en gewrichtsaansturing. |

Een sterke damzet volgens minimax betekent dus niet automatisch dat de fysieke beweging veilig of uitvoerbaar is.
