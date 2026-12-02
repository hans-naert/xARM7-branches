# Minimax bij het damspel

**Minimax** is een zoekmethode waarmee een programma een zet kiest door
mogelijke tegenzetten vooruit te bekijken. In dit project staat een
implementatie in
[`Xbox-controller-integratie/src/volledig_bord_3.py`](Xbox-controller-integratie/src/volledig_bord_3.py),
in de klasse `Agent`. Dit is een andere implementatie dan de Brighten-code
die in [damspel-logica.md](damspel-logica.md) wordt beschreven.

## Het idee

Het programma bekijkt mogelijke zetten en vraagt zich telkens af: *wat kan
de tegenstander daarna doen?* Het bouwt zo een **spelboom** van mogelijke
bordstanden.

In deze implementatie is een positieve score gunstig voor zwart en een
negatieve score gunstig voor wit:

- Bij een zwarte beurt kiest **MAX** de hoogste score.
- Bij een witte beurt kiest **MIN** de laagste score.
- Beiden worden verondersteld de voor hen beste beschikbare zet te kiezen.

De AI kan zowel voor zwart als voor wit een zet zoeken. Het resultaat is
de beste zet volgens de onderzochte boom en de gebruikte scorefunctie,
niet noodzakelijk de objectief beste zet.

## Voorbeeld

Stel dat zwart tussen zet A en zet B kan kiezen. Daarna kiest wit telkens
de reactie met de laagste score:

```mermaid
flowchart TD
    Z["Zwart: MAX kiest"]
    A["Zet A: wit kiest MIN"]
    B["Zet B: wit kiest MIN"]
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

Wit kan na A de score tot **1** verlagen en na B tot **2**. Zwart kiest
dan B: die levert bij de beste reactie van wit de hoogste van de twee
overblijvende scores op.

## Zoekdiepte en beoordeling

De zoekdiepte geeft aan hoeveel **afzonderlijke zetten** de zoekboom
vooruitgaat. De standaardwaarde in deze code is `3`; bij een zoekdiepte
van 3 worden dus maximaal drie opeenvolgende zetten vooruit bekeken,
tenzij een partij eerder eindigt.

Aan het einde van een tak geeft `evaluate_board` de bordstand een score.
De huidige functie geeft onder meer:

- `+100.000` bij een overwinning voor zwart en `-100.000` voor wit;
- `0` bij een beëindigde partij zonder winnaar;
- voor een gewone schijf een basiswaarde van `100`, met een extra
  positiewaarde;
- voor een dam een basiswaarde van `300`.

Zwarte stukken dragen positief bij aan de score, witte negatief. Dit zijn
punten uit de **beoordelingsfunctie**, geen spelpunten. Een grotere
zoekdiepte kan meer mogelijkheden onderzoeken, maar kost doorgaans meer
rekentijd en garandeert geen betere zet in elke situatie.

## Alpha-beta pruning

**Alpha-beta pruning** slaat takken over die de uiteindelijke minimaxkeuze
niet meer kunnen veranderen, gegeven de al onderzochte mogelijkheden.
`alpha` en `beta` houden daarvoor grenzen bij tijdens de zoekopdracht.
Het resultaat blijft de minimaxscore voor de onderzochte diepte, terwijl
mogelijk minder bordstanden hoeven te worden bekeken. De tijdswinst hangt
onder meer af van de volgorde waarin zetten worden onderzocht.

## Van keuze naar robot

```mermaid
flowchart TD
    Bord["Huidige bordstand"]
    Regels["pydraughts: mogelijke zetten"]
    Zoek["Agent: minimax en alpha-beta"]
    Score["evaluate_board: score van eindstanden"]
    Zet["Gekozen begin- en eindvak"]
    Game["CheckerGame: zet toepassen"]
    Robot["Arm: zet fysiek of in de scene uitvoeren"]

    Bord --> Regels
    Regels --> Zoek
    Zoek <--> Score
    Zoek --> Zet
    Zet --> Game
    Game --> Robot
```

De `CheckerGame` gebruikt `pydraughts` voor de bordstand en de beschikbare
zetten; voor een 10 × 10-bord kiest de code de variant `international`.
`minimax` probeert een zet tijdelijk met `push` en maakt die daarna met
`pop` weer ongedaan. Na de keuze wordt de zet op de spelstand toegepast en
vraagt het programma de uitvoering van de bordbeweging.

De code geeft uit de gekozen zet alleen het **begin- en eindvak** door aan
`execute_move`. Die functie kiest vervolgens de eerste geldige zet met
diezelfde eindpunten. Als meerdere geldige zetten dezelfde eindpunten
zouden hebben maar een verschillend slagpad, verdient die omzetting dus
extra controle. De integratie en fysieke uitvoering zijn hier niet getest.

## Niet verwarren met bewegingsplanning

Minimax kiest **welke damzet** gespeeld wordt. MoveIt en de robotaansturing
gaan over **hoe de arm beweegt**. Een goede damzet betekent dus niet
automatisch dat de fysieke beweging veilig of uitvoerbaar is.
