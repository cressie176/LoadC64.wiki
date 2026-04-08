# Wiki TODOs

- Move Game-Catalogue-Sources-screens to their own folder (catalogue-sources). Group the "Game-" prefix

# POC TODOs

## Add Import Compilations step

Specs: `Load64-wiki/screens/import/Import-Compilations-Screen.md`

- Add step 7 (Compilations) to the import wizard between Profiles and Summary. The screen is a multi-select checklist of all compilations in alphabetical order. The first entry is always `Add new compilation…` (no checkbox) — selecting it navigates to the Compilation Edit screen in import mode; on save the new compilation is created and the user returns here with it pre-selected.
- [Next] advances to Import Summary with selections applied. [Back] returns to Import Profiles. Escape returns to Import Profiles without discarding selections.
- BOTTOM BAR shows `<n> selected` when compilations are selected; empty otherwise.
- Compilation Edit screen in import mode: [Save] returns to Import Compilations with the new compilation pre-selected; [Cancel] returns to Import Compilations without creating anything.
- Wire [Next] on Import Profiles to Import Compilations (was Import Summary).
- Wire Escape on Import Summary to Import Compilations (was Import Profiles).
- Add compilations to the data saved by [Confirm] on Import Summary.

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

---

## Redesign import fetch flow

Specs:
- `Load64-wiki/Game-Import.md`
- `Load64-wiki/screens/import/Import-Candidate-Screen.md`
- `Load64-wiki/screens/games/Game-Info-Edit-Screen.md`
- `Load64-wiki/screens/games/Game-Catalogue-Selection-Screen.md`
- `Load64-wiki/screens/games/Game-Catalogue-Fetch-Screen.md`
- `Load64-wiki/screens/import/Import-Summary-Screen.md`
- `Load64-wiki/screens/games/Game-Catalogue-Sources-List-Screen.md`

The import journey has been redesigned. The Sources screen is no longer part of the import flow. The import steps are now: Candidate → Game Info → Media → Controls → Profiles → Compilations → Summary.

### Import Candidate screen

- Change [Next] destination from the Game Catalogue Sources List screen to the Game Info Edit screen (import mode).

### Game Info Edit screen — import mode

The screen now has two import-mode wireframe states:

**Before fetch:** Top bar shows `[Fetch]  [Next]  [Back]`. Form shows only current values (no imported column). Breadcrumb is `Import Games > <Title> > Game Info`.

**After fetch:** Top bar shows `[Fetch]  [Next]  [Back]`. Breadcrumb updates to `Import Games > <Title> > Game Info > <Source>` (e.g. `GameBase64: 243`). Imported column appears for fields where fetched value differs from current value.

- Add [Fetch] CTA to the top bar in import mode. Navigates to the Game Catalogue Selection screen.
- Replace [Save] with [Next] in import mode. [Next] saves current field values, records confidence tracking (acceptance/rejection of each fetched field), and navigates to Import Media.
- [Back] in import mode returns to Import Candidate (not Sources).
- [Save] / [Cancel] remain in simple edit mode (reached from Game Management) and are unchanged.

### Game Catalogue Selection screen (new)

New screen at `src/screens/games/game-catalogue-selection/GameCatalogueSelectionScreen.tsx`.

- Lists all supported catalogues (both linked and unlinked) alphabetically. Each row shows catalogue name only.
- Selecting a catalogue navigates to the Game Catalogue Fetch screen for that catalogue.
- [Back] returns to Game Info Edit.
- Breadcrumb: `Import Games > <Title> > Game Info > Catalogues` (import mode) or `<Game Title> > Game Info > Catalogues` (simple edit mode).

### Game Catalogue Fetch screen (new)

New screen at `src/screens/games/game-catalogue-fetch/GameCatalogueFetchScreen.tsx`.

- Shows a single ID field labelled `<Catalogue Name> ID *`, pre-populated if a source ID is already known for this game and catalogue.
- [Fetch] triggers a simulated async fetch (Pattern B: form non-interactive, bottom bar shows `Fetching from <Catalogue Name>…`). On success, saves the ID as the catalogue source for this game (creating or replacing), then returns to Game Info Edit with the fetched data loaded into the imported column and the breadcrumb updated to `… > Game Info > GameBase64: 243` (etc.).
- If the user edits the ID before fetching, the new ID is saved to the catalogue source on success.
- [Cancel] returns to Game Catalogue Selection without saving.
- [Back] (top bar) returns to Game Catalogue Selection.
- Simulate fetch data: use realistic placeholder data for the selected catalogue (title, publisher, year, notes). The simulated fetch should return data that differs from the game's current values on at least one field to make the imported column visible.
- Breadcrumb: `Import Games > <Title> > Game Info > Catalogues > <Catalogue Name>` (import mode) or `<Game Title> > Game Info > Catalogues > <Catalogue Name>` (simple edit mode).

### Import Summary screen

- Remove the [Manage Sources] CTA from the top bar. Top bar now shows `[Confirm]  [Back]` only.
- Remove any code that navigates to the Game Catalogue Sources List screen from Import Summary.

### Game Catalogue Sources List screen

- Remove any import-mode behaviour (no more fetch-on-select, no `Import Games` breadcrumb variant).
- The context menu for list rows now has only `Remove` (no `Fetch`).
- This screen is only reachable from Game Management, not from the import flow.

### Navigation wiring summary

- Import Candidate [Next] → Game Info Edit (import mode)
- Game Info Edit [Fetch] → Game Catalogue Selection
- Game Catalogue Selection (select row) → Game Catalogue Fetch
- Game Catalogue Fetch [Fetch] (success) → Game Info Edit (import mode, imported column populated)
- Game Catalogue Fetch [Cancel] / [Back] → Game Catalogue Selection
- Game Catalogue Selection [Back] → Game Info Edit
- Game Info Edit [Next] → Import Media
- Game Info Edit [Back] (import mode) → Import Candidate
- Import Summary top bar: [Confirm] and [Back] only

---

## Fix snapshot and screenshot save outcome messages

Specs:
- `Load64-wiki/screens/now-playing/Now-Playing-Screen.md`
- `Load64-wiki/screens/now-playing/Now-Playing-Take-Snapshot-Screen.md`
- `Load64-wiki/screens/now-playing/Now-Playing-Take-Screenshot-Screen.md`

Save outcome messages for snapshot and screenshot operations must appear on the **Now Playing screen** after returning from the sub-screen, not on the sub-screen itself (which navigates away immediately on save).

### Now Playing screen — bottom bar

After returning from Take Snapshot, display one of:

- `Snapshot saved: <filename>` — where `<filename>` is the full filename including timestamp (e.g. `gameplay-2026-03-29-14-32-11.vsf`)
- `Failed to save snapshot: <reason>`

After returning from Take Screenshot, display one of:

- `Screenshot saved: <filename>` — where `<filename>` is the saved filename (e.g. `gameplay.png`)
- `Failed to save screenshot: <reason>`

These messages replace whatever was previously in the bottom bar. They persist until the user navigates away or selects a different action (at which point the usual context-sensitive message for the selected action takes over).

### Take Snapshot and Take Screenshot screens

Remove any bottom bar message states from these screens. The bottom bar on both is purely structural (no messages shown while the screen is open).

### No other changes

Do not change any navigation, form behaviour, or other bottom bar messages. This is a targeted fix to message placement only.
