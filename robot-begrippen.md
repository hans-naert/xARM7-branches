# Begrippen bij de robotaansturing

Deze uitleg sluit aan bij
[`dambord_move.py` van Brighten](brighten/src/dambord_move.py) en het
[bewegingsschema](robot-aansturing.md). De getallen en voorbeelden zijn
bedoeld om de begrippen te verduidelijken, niet als instellingen voor de
fysieke robot.

## Positie, oriëntatie en pose

De **positie** van de grijper zegt waar die zich bevindt, bijvoorbeeld
`(x, y, z)` in meter ten opzichte van de robotbasis. De **oriëntatie** zegt
hoe de grijper gedraaid is. Samen vormen positie en oriëntatie een **pose**.

Om een schijf op te pakken is niet alleen de juiste positie nodig: de
grijper moet ook in een geschikte richting wijzen.

## Gewrichtshoeken

De xArm7 heeft zeven bewegende gewrichten. Hun hoeken vormen samen een
vector, in de code `q` genoemd:

```text
q = [q1, q2, q3, q4, q5, q6, q7]
```

In de kinematicaberekeningen staan deze hoeken in **radialen**. Voorbeelden:
0 radialen is 0°, π/2 radialen is 90° en π radialen is 180°. Let op: deze
`q` met zeven hoeken is **geen quaternion**.

## Quaternion

Een quaternion is een manier om een **oriëntatie** voor te stellen met vier
getallen. In ROS wordt doorgaans de volgorde `(x, y, z, w)` gebruikt. Voor
een geldige rotatie wordt een genormaliseerde quaternion gebruikt: de som
van de kwadraten van de vier componenten is 1.

Een nuttig voorbeeld is `(0, 0, 0, 1)`: dat stelt geen rotatie voor.
`(1, 0, 0, 0)` stelt een rotatie van 180° rond de X-as voor. De quaternion
met alle tekens omgekeerd beschrijft dezelfde oriëntatie.

Het script stelt de gewenste neerwaartse oriëntatie in de berekening voor met
de **rotatiematrix** `R_OMLAAG`, niet met een quaternionvariabele. Het
commentaar bij die matrix vermeldt wel de overeenkomstige quaternion
`(1, 0, 0, 0)`. Of de grijper daarmee daadwerkelijk naar beneden wijst,
hangt af van de gebruikte assen en referentieframes.

## Voorwaartse kinematica: FK

Voorwaartse kinematica beantwoordt de vraag:

> Als ik de zeven gewrichtshoeken ken, waar staat de grijper dan en hoe is
> die gedraaid?

De functie `fk(q)` combineert het geometrische robotmodel met de
gewrichtshoeken. Ze geeft een transformatiematrix voor het grijperpunt en
de tussenliggende gewrichtsframes terug. Een transformatiematrix combineert
positie en oriëntatie in één matrix.

## Inverse kinematica: IK

Inverse kinematica stelt de omgekeerde vraag:

> Welke gewrichtshoeken kunnen de grijper naar een gewenste pose brengen?

Bij zeven gewrichten kunnen meerdere armstanden dezelfde grijperpose
opleveren. Sommige doelposities zijn niet bereikbaar of voldoen niet aan
de gekozen beperkingen. IK berekent een mogelijke **eindstand**, niet
automatisch een veilig, botsingsvrij traject ernaartoe.

In het script wordt `_ik_dls` gebruikt voor de klaarstand; `ik` wordt
gebruikt bij andere bewegingen. Beide werken iteratief vanuit een beginstand
en gebruiken de Jacobiaan om de gewrichtshoeken bij te stellen.

## Jacobiaan

De Jacobiaan beschrijft hoe kleine veranderingen van de gewrichtshoeken de
positie en oriëntatie van de grijper beïnvloeden. In deze code is het een
matrix met **6 rijen en 7 kolommen**:

- Elke kolom hoort bij één van de zeven gewrichten.
- De eerste drie rijen beschrijven het effect op de X-, Y- en
  Z-beweging van het grijperpunt.
- De laatste drie rijen beschrijven het effect op de hoeksnelheid rond de
  drie assen. Dit zijn niet eenvoudigweg de afgeleiden van roll, pitch en
  yaw.

De Jacobiaan hangt af van de huidige armstand. Daarom berekent de IK-lus
haar opnieuw wanneer de berekende gewrichtshoeken veranderen.

## Damped least squares

De IK-code vergelijkt de huidige berekende grijperpose met de gewenste pose.
Via de Jacobiaan berekent ze vervolgens een kleine aanpassing van de
gewrichtshoeken. Dit herhaalt ze totdat de fout klein genoeg is of het
maximumaantal iteraties is bereikt.

De gebruikte techniek heet **damped least squares**. De demping helpt om de
berekening minder gevoelig te maken voor heel grote aanpassingen bij
moeilijke armstanden. De code beperkt daarnaast de grootte van een stap en
houdt de berekende hoeken binnen de ingestelde grenzen. Dit garandeert niet
dat elke doelpose bereikbaar is of dat een beweging veilig is.

## MoveIt en trajectplanning

MoveIt plant hoe de arm van een beginstand naar een doel kan bewegen,
rekening houdend met het robotmodel en de beschikbare planning scene.
De planning scene bevat onder meer de bekende omgeving en objecten, zoals
het bord en de schijven.

Een succesvolle planning is alleen relevant voor de echte beweging als de
robot ook daadwerkelijk het gecontroleerde traject volgt. In de huidige
Brighten-code kan de fysieke robot rechtstreeks doelhoeken ontvangen in
plaats van dat traject. Zie [feedback.md](main/feedback.md) en het
[bewegingsschema](robot-aansturing.md) voor dit aandachtspunt.
