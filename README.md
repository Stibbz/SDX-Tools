<div align="center">

# SDX Tools

**A Revit add-in for things that should be native, but aren't.**

[Download the latest release](https://github.com/Stibbz/SDX-Tools/releases/latest) | [Documentation](https://stibbz.github.io/SDX-Tools/docs/)

![Revit 2024](https://img.shields.io/badge/Revit-2024-0696D7?style=flat-square&logo=autodesk&logoColor=white)
![Revit 2025](https://img.shields.io/badge/Revit-2025-0696D7?style=flat-square&logo=autodesk&logoColor=white)
![Revit 2026](https://img.shields.io/badge/Revit-2026-0696D7?style=flat-square&logo=autodesk&logoColor=white)
![Revit 2027](https://img.shields.io/badge/Revit-2027-0696D7?style=flat-square&logo=autodesk&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Windows-0078D4?style=flat-square)

**Click a language to expand or collapse it. / Klik op een taal om uit of in te klappen.**

</div>

---

<details open>
<summary><h2>English</h2></summary>

SDX Tools adds a dedicated **SDX** ribbon tab to Revit with practical tools for repetitive jobs, CAD coordination, view management, sheets, and annotation. It supports **Revit 2024, 2025, 2026, and 2027** on Windows. The tools themselves are in English.

### Install

1. Close Revit.
2. Open the [latest release](https://github.com/Stibbz/SDX-Tools/releases/latest) and download **`SDX-Updater.ps1`**.
3. Open PowerShell in the folder that contains the file and run:

   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\SDX-Updater.ps1
   ```

4. Choose the Revit versions you want SDX Tools installed for, choose **Stable** (recommended) or **Preview**, then select **Install / Update**.
5. Start Revit. The first time, Revit asks whether to load the add-in: choose **Always Load**. The **SDX** tab appears in the ribbon.

Later updates are downloaded from inside Revit and applied the next time you start Revit. You do not need to run the script again.

<details>
<summary><strong>Manual installation (if the script is blocked)</strong></summary>

1. Close Revit.
2. Download `SDX-Tools-<version>.zip` from the latest release and unzip it.
3. For your Revit year, copy **both** of these from the zip into `%APPDATA%\Autodesk\Revit\Addins\<year>\`:
   - `SDX.addin`
   - the `SDX` folder

   For Revit 2026 the result must look like this:

   ```text
   %APPDATA%\Autodesk\Revit\Addins\2026\SDX.addin
   %APPDATA%\Autodesk\Revit\Addins\2026\SDX\SDX.Loader.dll
   %APPDATA%\Autodesk\Revit\Addins\2026\SDX\current.json
   %APPDATA%\Autodesk\Revit\Addins\2026\SDX\versions\<version>\SDX.dll
   ```

4. Start Revit and choose **Always Load** when asked.

Do not copy the loose `SDX.dll` from the zip; the add-in does not use it. To uninstall, close Revit and delete `SDX.addin` and the `SDX` folder.

</details>

### Updates

SDX Tools checks for updates when Revit starts.

- **Stable** is the default and receives completed releases.
- **Preview** gives early access to upcoming releases, including tools that are still being developed.
- Change the channel in **SDX > Preferences**.

### Tools

You can show or hide individual tools in **Preferences**; your choices survive updates. Ribbon panels without visible tools are hidden automatically.

#### Manage

| Tool | Description |
|---|---|
| Preferences | Configure SDX Tools: tool visibility, update channel, AutoSync, usage statistics and more. |
| SDX Settings | Accent colours and Revit interface and canvas theme switches. |
| Send Feedback | Send a bug report, suggestion or feedback directly from Revit. |
| Batch Link Files | Link every DWG and RVT in a folder in one operation, with positioning and workset controls. Supports imported CAD and cloud CAD links. |
| Fix Line Patterns | Correct imported CAD line-pattern segment lengths from dash and gap values encoded in the pattern name, after a preview. |
| AutoSync | Save and sync to central automatically at set intervals. |
| Addins Visibility | Show or hide the ribbon tabs of other add-ins. |
| Project Tab Colors | Colour Revit document tabs per project. |

#### Selection and parameters

| Tool | Description |
|---|---|
| Select by Parameter | Select model elements that match a chosen parameter value, including family and non-filterable parameters. |
| Filter by Parameter | Create a view filter in a guided flow: choose categories, a parameter and a rule, then apply. |
| Select by Family | Pick an element and select every instance of the same family in the model. |
| Phase Parameter Sync | Keep the locked SP_PhaseCreated[L] and SP_PhaseDemolished[L] parameters in sync with their source values, automatically or on demand. |

#### CAD and links

| Tool | Description |
|---|---|
| CAD Layer Manager | Manage CAD layer and imported-CAD group visibility, search layers, build rule expressions and stage graphic overrides before applying them to the view or its template. |
| Hide CAD Layer | Click a line, text or point in an imported CAD drawing to hide its whole layer in the current view. |

#### Productivity and geometry

| Tool | Description |
|---|---|
| Section / Scope Box | Toggle section-box visibility in 3D views and scope-box visibility in other views, also when a view template is applied. |
| Free Dims | Place horizontal, vertical or aligned dimensions between picked points, independent of elements. |
| Edit Free Dims | Select the Free Dims helper lines in the active view. |
| Move Geo | Move selected elements by exact X/Y/Z offsets in millimetres, with a preview. |
| Unhide All | Unhide every individually hidden element in the active view. |
| Allow / Disallow Join | Allow or disallow wall-end joins across selected walls. |
| Join Geometry | Join selected elements, or remove joins from a picked element. |

#### Views, sheets and annotation

| Tool | Description |
|---|---|
| Template Sync | Keep view templates in sync across sets, with baseline comparison, merging and exclusion rules. Hidden by default; enable it in Preferences. |
| Reference Sections | Place reference sections for near-perpendicular sections in the active section or elevation. |
| Level Extents | Align level extents to the crop region of the active section or elevation. |
| Align Viewports | Align the crop regions of viewports on a sheet to a reference viewport, without moving the viewports. |
| Match Sheet Positions | Copy viewport positions and view assignments from one sheet to another. |
| Slope Lines | Draw hachure slope lines between a top and a bottom boundary, sized for the view scale. |

### Usage statistics and privacy

Usage reporting shows which tools are useful and whether a release introduces failures. You can see exactly what would be sent, and turn it off, in **SDX Settings > General > Telemetry > Review...**.

At most once per day a small report is sent with: tool names and success, failure or cancel counts, a random install ID, the SDX Tools version, the Revit version and build, the update channel and the date.

Never sent: user, machine or domain names, file paths, project, family or model names, model contents, or anything you type. The install ID is a random value created on your computer; deleting `%AppData%\SDX\` resets it. If sending fails, Revit is not affected.

### Feedback

Use **SDX > Send Feedback** in Revit to report bugs, request features or share suggestions.

</details>

<details>
<summary><h2>Nederlands</h2></summary>

SDX Tools voegt een eigen **SDX**-tabblad toe aan Revit met praktische tools voor repetitief werk, CAD-co&ouml;rdinatie, viewbeheer, sheets en annotaties. Het werkt met **Revit 2024, 2025, 2026 en 2027** op Windows. De tools zelf zijn Engelstalig.

### Installatie

1. Sluit Revit.
2. Open de [nieuwste release](https://github.com/Stibbz/SDX-Tools/releases/latest) en download **`SDX-Updater.ps1`**.
3. Open PowerShell in de map met het bestand en voer uit:

   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\SDX-Updater.ps1
   ```

4. Kies voor welke Revit-versies je SDX Tools wilt installeren, kies **Stable** (aanbevolen) of **Preview** en klik op **Install / Update**.
5. Start Revit. De eerste keer vraagt Revit of de add-in geladen mag worden: kies **Altijd laden** (Always Load). Het **SDX**-tabblad verschijnt in het lint.

Latere updates worden vanuit Revit gedownload en de volgende keer dat je Revit start toegepast. Je hoeft het script dan niet opnieuw uit te voeren.

<details>
<summary><strong>Handmatige installatie (als het script geblokkeerd wordt)</strong></summary>

1. Sluit Revit.
2. Download `SDX-Tools-<versie>.zip` van de nieuwste release en pak het uit.
3. Kopieer voor jouw Revit-jaar **beide** onderdelen uit de zip naar `%APPDATA%\Autodesk\Revit\Addins\<jaar>\`:
   - `SDX.addin`
   - de map `SDX`

   Voor Revit 2026 moet het resultaat er zo uitzien:

   ```text
   %APPDATA%\Autodesk\Revit\Addins\2026\SDX.addin
   %APPDATA%\Autodesk\Revit\Addins\2026\SDX\SDX.Loader.dll
   %APPDATA%\Autodesk\Revit\Addins\2026\SDX\current.json
   %APPDATA%\Autodesk\Revit\Addins\2026\SDX\versions\<versie>\SDX.dll
   ```

4. Start Revit en kies **Altijd laden** als daarom gevraagd wordt.

Kopieer niet het losse `SDX.dll` uit de zip; de add-in gebruikt dat bestand niet. Verwijderen: sluit Revit en verwijder `SDX.addin` en de map `SDX`.

</details>

### Updates

SDX Tools zoekt bij het starten van Revit naar updates.

- **Stable** is de standaard en ontvangt afgeronde releases.
- **Preview** geeft vroege toegang tot komende releases, inclusief tools die nog in ontwikkeling zijn.
- Het kanaal wijzig je in **SDX > Preferences**.

### Tools

In **Preferences** kun je per tool aangeven of die zichtbaar is; die keuzes blijven bij updates behouden. Lintpanelen zonder zichtbare tools worden automatisch verborgen.

#### Manage

| Tool | Omschrijving |
|---|---|
| Preferences | Stel SDX Tools in: zichtbaarheid van tools, updatekanaal, AutoSync, gebruiksstatistieken en meer. |
| SDX Settings | Accentkleuren en schakelaars voor het thema van de Revit-interface en het tekenvlak. |
| Send Feedback | Stuur een foutmelding, suggestie of feedback rechtstreeks vanuit Revit. |
| Batch Link Files | Koppel alle DWG- en RVT-bestanden in een map in &eacute;&eacute;n keer, met opties voor positie en worksets. Ondersteunt ge&iuml;mporteerde CAD en cloud-CAD-koppelingen. |
| Fix Line Patterns | Herstel de segmentlengtes van ge&iuml;mporteerde CAD-lijnpatronen aan de hand van streep- en spatiewaarden in de patroonnaam, na een voorbeeld. |
| AutoSync | Sla automatisch op en synchroniseer met central op ingestelde intervallen. |
| Addins Visibility | Toon of verberg de lint-tabbladen van andere add-ins. |
| Project Tab Colors | Geef documenttabbladen in Revit per project een kleur. |

#### Selectie en parameters

| Tool | Omschrijving |
|---|---|
| Select by Parameter | Selecteer modelelementen met een gekozen parameterwaarde, ook voor familie- en niet-filterbare parameters. |
| Filter by Parameter | Maak een viewfilter via een stapsgewone werkwijze: kies categorie&euml;n, een parameter en een regel en pas toe. |
| Select by Family | Kies een element en selecteer alle instanties van dezelfde familie in het model. |
| Phase Parameter Sync | Houd de vergrendelde parameters SP_PhaseCreated[L] en SP_PhaseDemolished[L] gelijk aan hun bronwaarden, automatisch of op verzoek. |

#### CAD en koppelingen

| Tool | Omschrijving |
|---|---|
| CAD Layer Manager | Beheer de zichtbaarheid van CAD-lagen en ge&iuml;mporteerde CAD-groepen, zoek lagen, bouw regelexpressies en bereid grafische overschrijvingen voor voordat je ze toepast op de view of het viewtemplate. |
| Hide CAD Layer | Klik op een lijn, tekst of punt in een ge&iuml;mporteerde CAD-tekening om de hele laag in de huidige view te verbergen. |

#### Productiviteit en geometrie

| Tool | Omschrijving |
|---|---|
| Section / Scope Box | Schakel de zichtbaarheid van sectiekaders in 3D-views en werkvlakken (scope boxes) in andere views om, ook als er een viewtemplate is toegepast. |
| Free Dims | Plaats horizontale, verticale of uitgelijnde maatvoering tussen gekozen punten, los van elementen. |
| Edit Free Dims | Selecteer de hulplijnen van Free Dims in de actieve view. |
| Move Geo | Verplaats geselecteerde elementen met exacte X/Y/Z-afstanden in millimeters, met een voorbeeld. |
| Unhide All | Maak elk afzonderlijk verborgen element in de actieve view zichtbaar. |
| Allow / Disallow Join | Sta wandeinde-verbindingen toe of niet voor geselecteerde wanden. |
| Join Geometry | Verbind geselecteerde elementen, of verwijder de verbindingen van een gekozen element. |

#### Views, sheets en annotatie

| Tool | Omschrijving |
|---|---|
| Template Sync | Houd viewtemplates gelijk binnen sets, met vergelijking met een uitgangssituatie, samenvoegen en uitsluitregels. Standaard verborgen; zet de tool aan in Preferences. |
| Reference Sections | Plaats referentiesecties voor bijna loodrechte secties in de actieve doorsnede of gevelaanzicht. |
| Level Extents | Lijn de uitgestrektheid van peilen uit op het uitsnedegebied van de actieve doorsnede of gevelaanzicht. |
| Align Viewports | Lijn de uitsnedegebieden van viewports op een sheet uit op een referentieviewport, zonder de viewports te verplaatsen. |
| Match Sheet Positions | Kopieer viewportposities en viewtoewijzingen van de ene sheet naar de andere. |
| Slope Lines | Teken schraaflijnen voor hellingen tussen een boven- en een onderrand, afgestemd op de viewschaal. |

### Gebruiksstatistieken en privacy

Gebruiksstatistieken laten zien welke tools nuttig zijn en of een release problemen veroorzaakt. Wat er precies verstuurd wordt zie je, en uitzetten kan, via **SDX Settings > General > Telemetry > Review...**.

Maximaal &eacute;&eacute;n keer per dag wordt een klein rapport verstuurd met: toolnamen en aantallen geslaagd, mislukt of geannuleerd, een willekeurig installatie-ID, de SDX Tools-versie, de Revit-versie en build, het updatekanaal en de datum.

Nooit verstuurd: gebruikers-, computer- of domeinnamen, bestandspaden, project-, familie- of modelnamen, modelinhoud of door jou getypte tekst. Het installatie-ID is een willekeurige waarde die op jouw computer wordt aangemaakt; door `%AppData%\SDX\` te verwijderen wordt het opnieuw aangemaakt. Als versturen mislukt, merkt Revit daar niets van.

### Feedback

Gebruik **SDX > Send Feedback** in Revit om fouten te melden, functies aan te vragen of suggesties te delen.

</details>
