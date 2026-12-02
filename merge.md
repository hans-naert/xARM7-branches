# Branches samenvoegen

We maken een nieuwe integratiebranch vanaf `Senne`. Daarna voegen we
achtereenvolgens `brighten`, `Xbox-controller-integratie` en `main` toe.
De oorspronkelijke branches blijven bestaan.

Voer de commando's uit in de **VS Code-terminal met PowerShell**. Start in de
map `branches` en open de map `Senne` in VS Code:

```powershell
cd .\Senne
code .
```

Controleer bij **Source Control** in VS Code of er geen niet-opgeslagen
wijzigingen zijn. Bewaar bestaande wijzigingen eerst.

## 1. Integratiebranch maken

Haal de laatste versie van `Senne` op en maak daarvan een nieuwe branch:

```powershell
git fetch origin Senne
git switch -c integratie-senne-brighten-xbox FETCH_HEAD
```

`FETCH_HEAD` is de versie die met het vorige `git fetch`-commando is
opgehaald. Gebruik bij elke volgende merge dus onmiddellijk de bijbehorende
`fetch` en `merge` na elkaar.

## 2. Brighten toevoegen

```powershell
git fetch origin brighten
git merge --no-ff --no-commit FETCH_HEAD
```

Bekijk de wijzigingen en eventuele conflicten via **Source Control** in
VS Code. Vergelijk vooral `dambord_move.py`, `dambord_setup.py` en
`draughts_board_node.py`. Gebruik de merge-editor om conflicten op te lossen
en stage de opgeloste bestanden in Source Control.

Controleer ook de automatisch samengevoegde wijzigingen. Rond daarna de
merge af met:

```powershell
git merge --continue
```

Als Git meldt dat alles al up-to-date is, is deze laatste stap niet nodig.

### Testen

Bouw de container en start de simulatie zonder robot-IP:

```powershell
docker compose build
docker compose run --rm xarm7-ctl planner
```

Controleer in simulatie de bordopstelling, bewegingen en gripper. Noteer wat
werkt en wat nog niet werkt voordat je verdergaat.

## 3. Xbox toevoegen

```powershell
git fetch origin Xbox-controller-integratie
git merge --no-ff --no-commit FETCH_HEAD
```

Bekijk en beoordeel de wijzigingen opnieuw in **Source Control**. Los
eventuele conflicten op, stage de bestanden en rond de merge af:

```powershell
git merge --continue
```

De Xbox-branch bevat ook de eerdere `keano`-commits. Controleer of dat nog zo
is als de branches intussen veranderd zijn. Let op de dubbele
gripperargumenten in `entrypoint.sh` en test het resultaat opnieuw in
simulatie. Test ook het stoppen van de controller als die beschikbaar is.

## 4. Main toevoegen

```powershell
git fetch origin main
git merge --no-ff --no-commit FETCH_HEAD
```

Bekijk de wijzigingen in **Source Control**, los eventuele conflicten op en
stage de bestanden. Rond de merge af:

```powershell
git merge --continue
```

Behoud ook [feedback.md](main/feedback.md) en bespreek de feedback. Herhaal
de simulatietests. Fysieke robottests gebeuren pas na een afzonderlijke
veiligheidsbeoordeling en onder toezicht.

## 5. Review en merge naar main

Als de integratie getest is en het team akkoord gaat, publiceer je de branch:

```powershell
git push -u origin integratie-senne-brighten-xbox
```

Maak op GitHub een pull request van `integratie-senne-brighten-xbox` naar
`main`. Beschrijf daarin de uitgevoerde tests en bekende problemen. Na review
en goedkeuring kan het team de pull request mergen.

Als `main` ondertussen veranderd is, herhaal dan stap 4 en de relevante tests
vóór de definitieve merge.

## Een merge annuleren

Wil je een **nog niet afgeronde** merge annuleren:

```powershell
git merge --abort
```

Bewaar eerst eventuele wijzigingen die je tijdens die merge wilt behouden.
Eerdere afgeronde merges blijven bestaan.

De bovenliggende repository kan na het wisselen van branch aangeven dat de
`Senne`-submodule gewijzigd is. Pas die verwijzing alleen bewust aan.
