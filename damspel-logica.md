# Damspel en spellogica (`brighten`)

Dit document legt uit hoe het dambord, de spelstatus en het uitvoeren van zetten werken in [`brighten/src/dambord_move.py`](brighten/src/dambord_move.py).

> **Zie ook:**
> - [minimax.md](minimax.md) voor de aparte AI-implementatie met minimax in de Xbox-branch (`volledig_bord_3.py`).
> - [robot-aansturing.md](robot-aansturing.md) voor het bewegingsschema van de xArm7.
> - [feedback.md](main/feedback.md) voor bekende aandachtspunten uit de code review.

*(Deze beschrijving is gebaseerd op broncode-inspectie; de bewegingen zijn hiervoor niet fysiek op de robot getest.)*

---

## 1. Bord en beginstand

- **Formaat:** Een internationaal dambord van **10 × 10 vakjes**, met **50 donkere speelvakken**.
- **Notatie:** Elk speelvak heeft zowel een **vaknummer** (`1` t/m `50`) als een **kolom-rijnaam** (bijvoorbeeld `A1` of `B2`). Het script rekent elke vaknaam om naar een `(x, y)`-positie ten opzichte van de robotbasis.
- **Beginopstelling:** Bij een reset plaatst het script **20 witte** en **20 zwarte** schijven. **Wit begint.**
- **Bestaande scene overnemen:** Vindt het script bij het opstarten al schijven in een actieve MoveIt-planning scene, dan kan het die posities overnemen in plaats van de beginstand opnieuw op te bouwen.

---

## 2. Softwaremodel vs. fysieke werkelijkheid

Het script beheert de bordstatus op twee plekken tegelijk:

| Laag | Wat wordt bijgehouden? |
| --- | --- |
| **Python-klasse `Schijven`** | Welke vakjes bezet zijn (met welke schijf en kleur), welke kleur aan de beurt is, welke schijf als opgepakt geldt en hoeveel geslagen schijven naar de aflegplek zijn gebracht. |
| **MoveIt Planning Scene** | De 3D-objecten van het bord en de schijven die MoveIt en RViz gebruiken voor botsingscontrole en visualisatie. |

> **Let op:** Beide lagen vormen samen een **softwaremodel** van het bord. Ze controleren niet met sensoren of een echte schijf fysiek op dat vak ligt of daadwerkelijk stevig in de grijper zit. Een reset (`r`) zet dus alleen het model terug, niet de fysieke schijven op tafel.

---

## 3. Verloop van een zet

De gebruiker geeft een zet in als bijvoorbeeld `C3-D4`, of een meervoudige slag als `C3-E5-G7`. Het script verwerkt een zetreeks deelzet voor deelzet:

```mermaid
flowchart TD
    Invoer["Gebruiker voert zetreeks in<br/>bijv. C3-D4 of C3-E5-G7"]
    Vertaal["Controleer vaknamen en<br/>vertaal naar vaknummers"]
    Controle["Controleer deelzet:<br/>beginvak bezet, juiste kleur,<br/>doelvak leeg"]
    Slag["Zoek vijandelijke schijven<br/>op diagonale tussenlijn"]
    Pak["Beweeg naar schijf<br/>en pak ze op"]
    Plaats["Beweeg naar doelvak<br/>en laat schijf los"]
    Verwijder["Breng gevonden geslagen schijven<br/>naar de aflegplek"]
    Volgend{"Nog een deelzet?"}
    Wissel["Wissel kleur aan zet"]
    Stop["Stop reeks bij fout"]

    Invoer --> Vertaal
    Vertaal -->|"geldig"| Controle
    Vertaal -->|"ongeldige vaknaam"| Stop
    Controle -->|"geslaagd"| Slag
    Controle -->|"mislukt"| Stop
    Slag --> Pak
    Pak -->|"gelukt"| Plaats
    Pak -->|"mislukt"| Stop
    Plaats -->|"gelukt"| Verwijder
    Plaats -->|"mislukt"| Stop
    Verwijder -->|"gelukt of geen slag"| Volgend
    Verwijder -->|"mislukt"| Stop
    Volgend -->|"ja"| Controle
    Volgend -->|"nee"| Wissel
```

### Wat gebeurt er tijdens oppakken en plaatsen?

1. **Boven schijf positioneren:** De arm beweegt eerst naar een veilige hoogte boven het beginvak.
2. **Schijf oppakken:** Vóór het zakken wordt de schijf tijdelijk als botsingsobject uit RViz/MoveIt verwijderd. Daarna zakt de arm, sluit de grijper en registreert het script de schijf als opgepakt.
3. **Schijf plaatsen:** De arm beweegt naar het doelvak, opent de grijper en stijgt weer op.
4. **Scene bijwerken:** De schijf wordt op het nieuwe vak weer toegevoegd aan de MoveIt-planning scene.

---

## 4. Hoe werkt slaan?

Tijdens een zetreeks roept het script `vind_geslagen_schijven` aan:

- **Wat het script wél doet:** Als begin- en doelvak **op dezelfde diagonaal** liggen en **minstens twee vakafstanden** uit elkaar zijn, zoekt het naar schijven van de tegenstander daartussen. Na het plaatsen van de eigen schijf brengt de robot die geslagen schijven één voor één naar een aflegplek naast het bord.
- **Wat het script niet doet:** Het controleert niet de volledige officiële damregels (zoals slagplicht, meerslagverplichting of of het gekozen slagpad volledig reglementair is).

---

## 5. Overzicht van invoercommando's

| Categorie | Invoer | Werking |
| --- | --- | --- |
| **Zetten** | `C3-D4` | Verplaatst een schijf van het ene vak naar het andere (voorbeeldformaat; het doelvak moet leeg zijn). |
| | `C3-E5-G7` | Voert meerdere opeenvolgende deelzetten achter elkaar uit (bijvoorbeeld een meerslag). |
| **Handmatige bediening** | `C3` *(één vaknaam)* | Pakt de schijf op dat vak op, of plaatst een reeds vastgehouden schijf daar neer. |
| | `x B4` | Brengt de schijf op vak `B4` rechtstreeks naar de aflegplek. |
| **Spelstatus & scene** | `w` | Wisselt handmatig welke kleur aan zet is. |
| | `l` | Ververst de planning scene en toont een overzicht van alle schijven. |
| | `r` | Reset de bijgehouden bordstand en planning scene naar de beginstand. |
| **Grijper & controle** | `o` / `d` | Opent (`o`) of sluit (`d`) de grijper handmatig. |
| | `c` | Laat de arm kalibratiepunten boven het bord langsgaan. |
| | `q` | Sluit het programma af. |

---

## 6. Belangrijke beperkingen

- **Geen volledige dam-engine:** Bij een zetreeks controleert het script of het beginvak bezet is, of de juiste kleur aan zet is en of het doelvak leeg is. Regels voor looprichting, maximale afstand, verplichte slagen, promotie tot dam en spel-einde worden niet volledig afgedwongen.
- **Handmatige commando's omzeilen zetcontroles:** Invoer met één vaknaam en het `x`-commando volgen aparte bedieningspaden en voeren niet dezelfde controles uit als een zetreeks.
- **Geen automatische terugdraai bij fouten:** Mislukt een deelzet of het opruimen van een geslagen schijf halverwege, dan stopt de reeks. Bewegingen die fysiek al zijn uitgevoerd worden niet automatisch ongedaan gemaakt.
- **Planning ≠ gegarandeerd veilige fysieke beweging:** Test wijzigingen en zetten altijd eerst in simulatie. Zie [robot-aansturing.md](robot-aansturing.md) en [feedback.md](main/feedback.md).
