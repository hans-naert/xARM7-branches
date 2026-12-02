# Stappenplan: branches samenvoegen

Met dit stappenplan maak je één nieuwe integratiebranch vanaf `Senne` en voeg je daar achtereenvolgens `brighten`, `Xbox-controller-integratie` (inclusief `keano`) en `main` aan toe. De oorspronkelijke branches blijven daarbij ongewijzigd bestaan.

> **Zie ook:** [branches.md](branches.md) voor een overzicht van wat elke branch bevat, en [feedback.md](main/feedback.md) voor aandachtspunten bij de integratie.

## Overzicht van de volgorde

```mermaid
flowchart LR
    S["Start vanaf Senne<br/>nieuwe integratiebranch"]
    B["+ brighten<br/>merge & test"]
    X["+ Xbox-controller-integratie<br/>(bevat keano)<br/>merge & test"]
    M["+ main<br/>(bevat feedback.md)<br/>merge & test"]
    PR["Push & Pull Request<br/>naar main"]

    S --> B --> X --> M --> PR
```

## Voorbereiding

Voer alle commando's uit in de **VS Code-terminal met PowerShell**.

1. Start in de map `branches` en open de submodule `Senne` in VS Code:

   ```powershell
   cd .\Senne
   code .
   ```

2. Open **Source Control** in VS Code en controleer of er geen niet-opgeslagen of niet-gecommitte wijzigingen openstaan. Bewaar of commit bestaande wijzigingen eerst.

> **Hoe werkt `FETCH_HEAD`?**
> In de stappen hieronder gebruik je telkens `git fetch origin <branch>` gevolgd door `git merge ... FETCH_HEAD`. `FETCH_HEAD` verwijst altijd naar de versie die je met het **laatste** `git fetch`-commando hebt opgehaald. Voer `fetch` en `merge` dus altijd direct na elkaar uit.

---

## Stap 1: Integratiebranch aanmaken

Haal de nieuwste versie van `Senne` op en maak daar een nieuwe integratiebranch vanaf:

```powershell
git fetch origin Senne
git switch -c integratie-senne-brighten-xbox FETCH_HEAD
```

---

## Stap 2: `brighten` samenvoegen

### Commando's

```powershell
git fetch origin brighten
git merge --no-ff --no-commit FETCH_HEAD
```

### Waarop letten

1. Bekijk alle wijzigingen en eventuele conflicten in **Source Control** in VS Code.
2. Vergelijk in het bijzonder deze gedeelde bestanden:
   - `dambord_move.py`
   - `dambord_setup.py`
   - `draughts_board_node.py`
3. Los conflicten op met de **Merge Editor** en **stage** de opgeloste bestanden.
4. Loop ook automatisch samengevoegde bestanden na voordat je afrondt.
5. Rond de merge af (niet nodig als Git meldt dat alles al up-to-date is):

   ```powershell
   git merge --continue
   ```

### Testen in simulatie

Bouw de Docker-container en start de planner in simulatiemodus (zonder robot-IP):

```powershell
docker compose build
docker compose run --rm xarm7-ctl planner
```

Controleer in simulatie de **bordopstelling**, **armbewegingen** en **grijper**. Noteer wat werkt en wat nog problemen geeft voordat je naar stap 3 gaat.

---

## Stap 3: `Xbox-controller-integratie` samenvoegen

### Commando's

```powershell
git fetch origin Xbox-controller-integratie
git merge --no-ff --no-commit FETCH_HEAD
```

### Waarop letten

1. Beoordeel de wijzigingen in **Source Control**, los conflicten op en stage de bestanden.
2. Rond de merge af:

   ```powershell
   git merge --continue
   ```

3. Controleer specifiek:
   - **Commits uit `keano`:** de Xbox-branch bevat normaal ook het eerdere werk uit `keano`. Controleer of dat nog klopt als de branches intussen zijn gewijzigd.
   - **`entrypoint.sh`:** let op dubbele grijperargumenten.
4. Herhaal de simulatietest uit stap 2. Test ook het netjes stoppen van de Xbox-controller als die beschikbaar is.

---

## Stap 4: `main` samenvoegen

### Commando's

```powershell
git fetch origin main
git merge --no-ff --no-commit FETCH_HEAD
```

### Waarop letten

1. Beoordeel de wijzigingen in **Source Control**, los conflicten op en stage de bestanden.
2. Rond de merge af:

   ```powershell
   git merge --continue
   ```

3. Behoud [`feedback.md`](main/feedback.md) en bespreek de openstaande feedbackpunten met het team.
4. Herhaal de simulatietests.

> **Waarschuwing:** Voer geen tests uit op de fysieke robot zonder voorafgaande veiligheidsbeoordeling en toezicht.

---

## Stap 5: Publiceren, review en merge naar `main`

Als alle simulatietests geslaagd zijn en het team akkoord gaat:

1. Push de integratiebranch naar GitHub:

   ```powershell
   git push -u origin integratie-senne-brighten-xbox
   ```

2. Maak op GitHub een **Pull Request** van `integratie-senne-brighten-xbox` naar `main`.
3. Vermeld in de beschrijving welke tests zijn uitgevoerd en welke problemen eventueel nog openstaan.
4. Laat de Pull Request reviewen en goedkeuren voordat je mergt.

> **Tip:** Is `main` intussen bijgewerkt terwijl jullie werkten? Herhaal dan **stap 4** en de relevante simulatietests vóór de definitieve merge.

---

## Noodrem: een lopende merge annuleren

Loopt een **nog niet afgeronde** merge vast en wil je opnieuw beginnen? Annuleer dan alleen de huidige merge:

```powershell
git merge --abort
```

- Bewaar eerst eventuele handmatige aanpassingen die je niet kwijt wilt.
- Eerder afgeronde merges (stappen die al met `git merge --continue` zijn bevestigd) blijven gewoon bestaan.

> **Let op (submodules):** Doordat je in de map `Senne` van branch wisselt, kan de bovenliggende `branches`-repository melden dat de `Senne`-submodule is gewijzigd. Pas die submoduleverwijzing alleen bewust aan.
