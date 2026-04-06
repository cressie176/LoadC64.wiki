# Wiki TODOs

- Be consistent about where we should capturing / waiting...
  - The controls use the field element (works well), need to be sure we cant interact with the page
  - import uses bottom bar
  - take snapshot / screenshot uses the main area
  - what about escaping?
- Import SAMPLE working from Import Games > Discover
- Add an Update Load64 Catalogue to the Admin Menu under Import
- Review contextual messages
- Move Game-Catalogue-Sources-screens to their own folder (catalogue-sources). Group the "Game-" prefix
  - Game-Catalogue-Sources-List-Screen (needs a Next for Import context)

# POC TODOs

## Hitting Browse should populate the associated file input box

---

## Add Joystick Actions to Controls dropdown

---

## Fix Controller Families > game-turrican > Controls Bug

---

## Implement CTA control types rule

Spec: `Load64-wiki/screens/Screen-Documentation-Style-Guide.md` and `Load64-wiki/User-Experience.md` (CTA Controls section).

Top bar CTAs that navigate to a screen must be rendered as nav bar links. Top bar CTAs that open an overlay, trigger an action, or switch mode must be buttons. Form-area CTAs ([Save], [Cancel], etc.) must be buttons. Apply this consistently across all screens.

---

## Replace Controller Family Selection screen with Controller Family Assignment form

Spec: `Load64-wiki/screens/controllers/Controller-Family-Assignment-Screen.md`.

The Controller Detail screen > Family item currently navigates to a full-screen list picker. Replace it with a form screen containing a family dropdown (pre-populated with the current assignment, or None) and [Save] / [Cancel] buttons. [Save] saves the assignment and returns to Controller Detail. [Cancel] discards and returns to Controller Detail.

---

## Omit Source column from Key Mapping and Environment Variable list screens when owner is a profile

Specs: `Load64-wiki/screens/key-mappings/Key-Mapping-List-Screen.md` and `Load64-wiki/screens/environment-variables/Environment-Variable-List-Screen.md`.

Profiles have no parent to inherit from, so the Source column is meaningless in that context. When the owner is a profile, render the list without the Source column. For launch configuration and controller owners, keep Source as before.

---

## Game Catalogue Sources List — bottom bar hint when all catalogues are linked

Spec: `Load64-wiki/screens/games/Game-Catalogue-Sources-List-Screen.md`.

When all supported catalogues are already linked to a game, the [Add] CTA is hidden. Show a persistent bottom bar message: `<Game Title> is linked to all supported catalogues.`

---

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

## Apply menu group layout to Admin Hub

Spec: `Load64-wiki/screens/admin/Admin-Hub-Screen.md` and `Load64-wiki/User-Experience.md` (Menu Groups section).

Update the Admin Hub screen (`Load64-poc/src/screens/admin/AdminHubScreen.tsx` or equivalent) to render the LIST with three named groups and one ungrouped trailing item:

- **SYSTEM CONFIGURATION**: General Settings, Binaries
- **GAMING CONFIGURATION**: Controller Families, Controllers, Profiles, Compilations
- **TOOLS**: Import Games, Audit
- **Quit Load!64** (ungrouped, separated by a blank line after TOOLS)

Group headers (SYSTEM CONFIGURATION, GAMING CONFIGURATION, TOOLS) must be:
- Rendered visually distinct from selectable items (e.g. uppercase label in a muted colour or smaller text weight — choose a consistent treatment and apply it)
- Non-selectable: directional navigation (D-Pad Up/Down, Up/Down arrow) must skip over them
- Not focusable

All existing navigation behaviours are unchanged: selecting an item navigates to its target screen, focus wraps vertically, and returning from a sub-screen restores focus to the previously selected item.
