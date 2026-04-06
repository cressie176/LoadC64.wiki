# Wiki TODOs

- Review contextual messages
- Move Game-Catalogue-Sources-screens to their own folder (catalogue-sources). Group the "Game-" prefix
  - Game-Catalogue-Sources-List-Screen (needs a Next for Import context)

# POC TODOs

## Implement CTA control types rule

Spec: `Load64-wiki/screens/Screen-Documentation-Style-Guide.md` and `Load64-wiki/User-Experience.md` (CTA Controls section).

Top bar CTAs that navigate to a screen must be rendered as nav bar links. Top bar CTAs that open an overlay, trigger an action, or switch mode must be buttons. Form-area CTAs ([Save], [Cancel], etc.) must be buttons. Apply this consistently across all screens.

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

## Take Screenshot — media slot assignment

Spec: `Load64-wiki/screens/now-playing/Now-Playing-Take-Screenshot-Screen.md`.

Extend the Take Screenshot Review state FORM with a multi-select checklist that lets the user apply the captured screenshot to one or more media slots before saving.

### Checklist

Below the Name input, add an "Apply as media" section containing three independent checkboxes, all unchecked by default:

- `[ ] Loading Screen`
- `[ ] Title Screen`
- `[ ] Gameplay Screen`

The Cover slot must not be included. The checkboxes are part of the primary FORM focus region and are navigable with directional keys alongside the Name input.

### Save behaviour

When [Save] is pressed, save the screenshot file as before. Additionally, for each checked slot, assign the saved screenshot file to that slot in the game's media state, replacing any existing assignment for that slot.

If the "File already exists" overlay is shown and the user chooses Discard, neither the file nor any media slot assignments are applied. If the user chooses Overwrite or Rename-then-save, the media slot assignments are applied as normal.

### No data model changes

No new fields are required. The existing media slot assignments in the in-memory store are updated directly.

---

## Standardise waiting/capture states; remove controller assignment from games and profiles

Specs: `Load64-wiki/User-Experience.md` (Waiting and Capture States section), `Load64-wiki/screens/controls/Control-Edit-Screen.md`, `Load64-wiki/screens/games/Game-General-Control-Edit-Screen.md`, `Load64-wiki/screens/games/Game-Player-Control-Edit-Screen.md`, `Load64-wiki/screens/import/Import-Games-Screen.md`, `Load64-wiki/screens/now-playing/Now-Playing-Take-Screenshot-Screen.md`, `Load64-wiki/screens/now-playing/Now-Playing-Take-Snapshot-Screen.md`, `Load64-wiki/screens/games/Game-Management-Screen.md`, `Load64-wiki/screens/profiles/Profile-Detail-Screen.md`, `Load64-wiki/screens/profiles/Profile-List-Screen.md`.

### Waiting and capture state rules (three patterns)

**Pattern A — Field capture (Control Edit, Game General Control Edit, Game Player Control Edit)**

- While capture mode is active the entire form is non-interactive. No other field can be focused or edited.
- On `Control-Edit-Screen` (SDL controller events only): Escape cancels capture mode without changing the field. Bottom bar shows `Press a control to capture. Escape to cancel.`
- On `Game-General-Control-Edit-Screen` and `Game-Player-Control-Edit-Screen` (controller buttons and keyboard keys): any input including Escape is a valid capture target — there is no cancel mechanism. Bottom bar shows `Press a button or key to capture.` If a captured input is already mapped to another control in the game, it is rejected, the conflict message is shown in the bottom bar, and capture mode stays open. [X] clears all host inputs after capture mode exits.

**Pattern B — Async operation (Import Games)**

- While `Discovering…` the form is fully non-interactive. Escape is non-functional until discovery completes.

**Pattern C — Automatic capture on entry (Take Screenshot, Take Snapshot)**

- The Capture state is fully non-interactive. The screen always transitions to Review before any user input can be processed. No Escape handling needed.

### Remove controller assignment from games and profiles

- Remove the `Controllers` row from `Profile-Detail-Screen` SETTINGS list. Profile detail now shows: VICE Arguments, Key Mappings, Environment Variables.
- Remove the `Controllers` item from the `Game-Management-Screen` CONFIGURATION group. The group now contains: Controls, Profiles, VICE Arguments, Key Mappings, Environment Variables.
- Remove `ProfileController` from the seed data and store. No screen should navigate to a controller selection screen from a profile or game.
- Delete any `ControllerSelectionScreen` component and remove its route/navigation wiring.
- The Admin controllers screens (Controller List, Controller Detail, Controller Family Assignment) are unaffected.

---

## Implement DANGER ZONE group on Admin Hub and Game Management screens

Specs: `Load64-wiki/screens/admin/Admin-Hub-Screen.md`, `Load64-wiki/screens/games/Game-Management-Screen.md`, `Load64-wiki/User-Experience.md` (Menu Groups section).

Destructive menu items are now placed in a dedicated DANGER ZONE group, always the last group in the menu. The group header and its items must be rendered with a distinct visual treatment (e.g. red or warning colour) to make their destructive nature immediately obvious. The exact colour and styling are an implementation decision but must be applied consistently across both screens.

### Admin Hub Screen

- The `Quit Load!64` item moves from an ungrouped trailing position into a `DANGER ZONE` group as the fourth and final group.
- Remove the blank line separator that previously separated the ungrouped item from the TOOLS group.
- The group is rendered with the DANGER ZONE visual treatment.
- No navigation or behavioural changes — the Quit confirmation overlay is unchanged.

### Game Management Screen

- The `Delete Game` item moves from an ungrouped trailing position into a `DANGER ZONE` group as the fourth and final group.
- Remove the blank line separator that previously separated the ungrouped item from the CONFIGURATION group.
- The group is rendered with the DANGER ZONE visual treatment.
- No navigation or behavioural changes — the Delete Game confirmation overlay is unchanged.

### No data model changes

No seed data or store changes are required.
