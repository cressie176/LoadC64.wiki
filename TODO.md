# Wiki TODOs

- Be consistent about where we should capturing / waiting...
  - The controls use the field element (works well), need to be sure we cant interact with the page
  - import uses bottom bar
  - take snapshot / screenshot uses the main area
  - what about escaping?
- Import SAMPLE working from Import Games > Discover
- Review contextual messages
- Move Game-Catalogue-Sources-screens to their own folder (catalogue-sources). Group the "Game-" prefix
  - Game-Catalogue-Sources-List-Screen (needs a Next for Import context)

# POC TODOs


## Add Joystick Actions to Controls dropdown

---

## Implement CTA control types rule

Spec: `Load64-wiki/screens/Screen-Documentation-Style-Guide.md` and `Load64-wiki/User-Experience.md` (CTA Controls section).

Top bar CTAs that navigate to a screen must be rendered as nav bar links. Top bar CTAs that open an overlay, trigger an action, or switch mode must be buttons. Form-area CTAs ([Save], [Cancel], etc.) must be buttons. Apply this consistently across all screens.

## Now Playing — port separator

Spec: `Load64-wiki/screens/now-playing/Now-Playing-Screen.md`.

When Swap joystick ports is focused, display port assignments in the bottom bar separated by a diamond: `Port 1: <DeviceName A>  ◆  Port 2: <DeviceName B>`. Apply the same format after a swap.

---

## Carousel redesign

Spec: `Load64-wiki/screens/carousel/Game-Carousel-Screen.md`.

- Render as a perspective/3D layout where the selected game appears larger/closer than its neighbours, which appear larger than games further out. The number of visible games is responsive.
- Move game title, publisher, and year from the bottom bar to below the carousel (centred). Omit publisher and year if unknown.
- Update launch controls: add an Action column, rename section to "launch actions". In the bottom bar, show available actions as a diamond-separated list, e.g. `Load (B | CTRL+Enter) ◆ Continue (Y | Shift+Enter)`.

---

## Game Details screen redesign

Spec: `Load64-wiki/screens/games/Game-Details-Screen.md`.

- Move catalogue sources from the bottom bar into the DETAILS region, displayed inline alongside publisher and year. Omit the sources line if no catalogues are linked.
- The bottom bar is now empty by default; it shows contextual messages only when a disabled launch action is focused.

---

## Compilation List — Working, Broken, Total columns

Spec: `Load64-wiki/screens/compilations/Compilation-List-Screen.md`.

Replace the single `Number of Games` column with three right-aligned numeric columns: Working (games with at least one working ROM), Broken (games with no working ROMs), and Total (all games in the compilation).

---

## Remove Untested Games and add Import Compilations step

Specs: `Load64-wiki/screens/import/Import-Compilations-Screen.md`, `Load64-wiki/screens/compilations/Compilation-Edit-Screen.md`.

- Remove "Untested Games" as a reserved compilation from seed data and all POC references.
- Add step 7 (Compilations) to the import wizard between Profiles and Summary. The screen is a multi-select checklist of all compilations in alphabetical order. The first entry is always `Add new compilation…` (no checkbox) — selecting it navigates to the Compilation Edit screen in import mode; on save the new compilation is created and the user returns here with it pre-selected.
- [Next] advances to Import Summary with selections applied. [Back] returns to Import Profiles. Escape returns to Import Profiles without discarding selections.
- BOTTOM BAR shows `<n> selected` when compilations are selected; empty otherwise.
- Compilation Edit screen in import mode: [Save] returns to Import Compilations with the new compilation pre-selected; [Cancel] returns to Import Compilations without creating anything.
- Wire [Next] on Import Profiles to Import Compilations (was Import Summary).
- Wire Escape on Import Summary to Import Compilations (was Import Profiles).
- Add compilations to the data saved by [Confirm] on Import Summary.

---

## Apply menu group layout to Admin Hub and Game Management

Specs: `Load64-wiki/screens/admin/Admin-Hub-Screen.md`, `Load64-wiki/screens/games/Game-Management-Screen.md`, and `Load64-wiki/User-Experience.md` (Menu Groups section).

### Group header rules (apply to both screens)

Group headers must be:
- Rendered visually distinct from selectable items (e.g. uppercase label in a muted colour or smaller text weight — choose a consistent treatment and apply it to both screens)
- Non-selectable: directional navigation (D-Pad Up/Down, Up/Down arrow) must skip over them
- Not focusable

All existing navigation behaviours are unchanged: selecting an item navigates to its target screen, focus wraps vertically, and returning from a sub-screen restores focus to the previously selected item.

### Admin Hub

Update the Admin Hub LIST with three named groups and one ungrouped trailing item:

- **SYSTEM CONFIGURATION**: General Settings, Binaries
- **GAMING CONFIGURATION**: Controller Families, Controllers, Profiles, Compilations
- **TOOLS**: Import Games, Update Load!64 Catalogue, Audit
- **Quit Load!64** (ungrouped, separated by a blank line after TOOLS)

### Game Management

Update the Game Management LIST with three named groups and one ungrouped trailing item:

- **GAME**: Game Info, Catalogue Sources, ROMs, Snapshots
- **MEDIA**: Cover Thumbnail, Loading Screen, Title Screen, Gameplay Screen
- **CONFIGURATION**: Controls, Controllers, Profiles, VICE Arguments, Key Mappings, Environment Variables
- **Delete Game** (ungrouped, separated by a blank line after CONFIGURATION)

---

## Implement the Load!64 Catalogue Update screen

Spec: `Load64-wiki/screens/admin/Load64-Catalogue-Update-Screen.md`.

Add "Update Load!64 Catalogue" to the Admin Hub TOOLS group, between "Import Games" and "Audit". Selecting it navigates to a new `Load64CatalogueUpdateScreen`.

### Screen behaviour

The screen shows a read-only DETAILS region with three fields: Catalogue URL, Version, and Last updated.

- **Catalogue URL**: the URL from General Settings, truncated with ellipsis if too long. Shows `Not configured` if not set.
- **Version**: version string from the last imported catalogue. Shows `—` if never imported.
- **Last updated**: date and time of the last successful import in the format `D Mon YYYY at HH:MM`. Shows `Never` if never imported.

The [Update] CTA appears in the top bar only when a Catalogue URL is configured and no update is in progress. Activating [Update] simulates the update flow:

1. Hide [Update] and show `Updating catalogue…` in the bottom bar.
2. After a short simulated delay (e.g. 1.5 s), update the Version and Last updated fields to reflect a new version and the current date/time, then show `Catalogue updated successfully.` in the bottom bar and restore [Update].

[Back] and Escape both return to the Admin Hub. They remain available during the simulated update.

When no Catalogue URL is configured, [Update] is not shown and the bottom bar shows: `Catalogue features are disabled. Enter a Catalogue URL to enable them.`

### Seed data

Add a catalogue state record to the seed with a realistic version (e.g. `1.4.2`) and a last-updated timestamp a few weeks before today. Use this as the initial DETAILS values.

### Navigation wiring

- Admin Hub > Update Load!64 Catalogue → Load!64 Catalogue Update screen
- Load!64 Catalogue Update screen [Back] / Escape → Admin Hub
