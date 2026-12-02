# Damspel en spellogica

Dit document beschrijft de huidige implementatie in
[`brighten/src/dambord_move.py`](brighten/src/dambord_move.py). Andere
branches kunnen anders werken. De beschrijving is gebaseerd op de code;
de bewegingen zijn hiervoor niet op de robot getest.
De Xbox-branch bevat daarnaast een AI met minimax; zie [minimax.md](minimax.md).

## Bord en beginstand

Het script gebruikt een bord van **10 × 10 vakjes**, waarvan 50 donkere
vakjes bespeelbaar zijn. Het kent die vakjes zowel een nummer van 1 tot 50
als een naam met kolom en rij toe, bijvoorbeeld `A1` of `B2`. Het rekent een
vakje om naar een X- en Y-positie ten opzichte van de robotbasis.

Bij een reset maakt het script een beginstand met 20 witte en 20 zwarte
schijven. Wit begint. Als bij het opstarten al schijven in een beschikbare
MoveIt-planning scene gevonden worden, kan het script die posities
overnemen in plaats van de beginstand opnieuw op te bouwen.

## Welke toestand wordt bijgehouden?

De klasse `Schijven` houdt in Python onder meer bij:

- welke vakjes bezet zijn en welke schijf en kleur daar liggen;
- welke kleur aan de beurt is;
- welke schijf het script momenteel als opgepakt beschouwt;
- hoeveel geslagen schijven naar de aflegplek zijn gebracht.

Het script leest en wijzigt ook objecten in de **MoveIt-planning scene**.
Die scene en de Python-toestand zijn een model van het bord: ze bewijzen
niet dat een echte schijf fysiek op die plaats ligt of goed vastgepakt is.

## Verloop van een zet

```mermaid
flowchart TD
    Invoer["Gebruiker voert zetreeks in<br/>bijv. C3-D4"]
    Vertaal["Controleer vaknamen en<br/>vertaal naar vaknummers"]
    Controle["Controleer per deelzet:<br/>beginvak bezet, juiste kleur,<br/>doelvak leeg"]
    Slag["Zoek schijven van de andere kleur<br/>op een diagonale tussenlijn"]
    Pak["Beweeg naar de schijf<br/>en pak ze op"]
    Plaats["Beweeg naar het doelvak<br/>en laat de schijf los"]
    Verwijder["Breng gevonden geslagen schijven<br/>naar de aflegplek"]
    Volgend{"Nog een deelzet?"}
    Wissel["Wissel de kleur aan zet"]
    Stop["Stop bij een fout"]

    Invoer --> Vertaal
    Vertaal -->|"geldige vaknamen"| Controle
    Vertaal -->|"ongeldige vaknaam"| Stop
    Controle -->|"controles geslaagd"| Slag
    Controle -->|"controle mislukt"| Stop
    Slag --> Pak
    Pak -->|"gelukt"| Plaats
    Pak -->|"mislukt"| Stop
    Plaats -->|"gelukt"| Verwijder
    Plaats -->|"mislukt"| Stop
    Verwijder -->|"gelukt of niets gevonden"| Volgend
    Verwijder -->|"mislukt"| Stop
    Volgend -->|"ja"| Controle
    Volgend -->|"nee"| Wissel
```

`C3-D4` is een voorbeeld van het **invoerformaat**, niet noodzakelijk een
geldige zet in de huidige bordstand: het doelvak moet leeg zijn. Een
zetreeks kan meerdere vakjes bevatten, zoals `C3-E5-G7`; het script behandelt
die als opeenvolgende deelzetten.

Voor het oppakken beweegt de arm eerst boven de schijf en daarna omlaag.
De schijf wordt vóór het zakken uit de botsingsobjecten in RViz verwijderd.
Na het sluiten van de grijper registreert het script haar als opgepakt. Bij
het plaatsen wordt de grijper geopend, beweegt de arm omhoog en wordt het
object opnieuw in de planning scene geplaatst.

## Slaan

Bij een zetreeks zoekt `vind_geslagen_schijven` naar schijven van de andere
kleur tussen begin- en doelvak, **als beide punten op een diagonaal liggen**
en minstens twee vakafstanden uit elkaar zijn. Gevonden schijven worden na
het plaatsen naar een aflegplek naast het bord gebracht.

Deze detectie is niet hetzelfde als een volledige controle van de officiële
damregels. Het script controleert bijvoorbeeld niet volledig of een
slagtraject reglementair is, of slaan verplicht is of welke slag gekozen
moet worden.

## Invoercommando's

| Invoer | Betekenis |
| --- | --- |
| `C3-D4` | Voorbeeldformaat voor een zet van het ene vak naar het andere. |
| `C3-E5-G7` | Voorbeeldformaat voor opeenvolgende deelzetten. |
| Eén vaknaam | Een schijf oppakken of een vastgehouden schijf plaatsen. |
| `x B4` | De schijf op `B4` naar de aflegplek brengen. |
| `w` | Handmatig de kleur aan zet wisselen. |
| `l` | De scene verversen en een overzicht van schijven tonen. |
| `r` | De bijgehouden bordstand en planning scene naar de beginstand resetten. |
| `o` / `d` | Grijper openen / sluiten. |
| `c` | Kalibratiepunten boven het bord bezoeken. |
| `q` | Het programma stoppen. |

De voorbeelden zijn geen instructie om de fysieke robot te laten bewegen.
Een reset van het **model** verplaatst de fysieke schijven niet automatisch
terug naar de beginstand.

## Belangrijke beperkingen

- Het script is **geen volledige damspel-engine**. Bij een zetreeks
  controleert het wel de bezetting van begin- en doelvak en de kleur aan
  zet, maar niet alle regels voor richting, afstand, verplichte slagen,
  dammen/promotie of het einde van het spel.
- De invoer met één vaknaam en het handmatige `x`-commando zijn aparte
  bedieningstrajecten en voeren niet dezelfde zetreekscontroles uit.
- Als een deelzet of het verwijderen van een geslagen schijf mislukt,
  stopt de reeks. Reeds uitgevoerde fysieke bewegingen worden niet
  automatisch teruggedraaid.
- Een geldige invoer of een geslaagde planning garandeert geen veilige
  fysieke beweging. Zie het [bewegingsschema](robot-aansturing.md) en
  [feedback.md](main/feedback.md); test eerst in simulatie.
