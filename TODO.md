# Wiki TODOs

- Review contextual messages
- Move Game-Catalogue-Sources-screens to their own folder (catalogue-sources). Group the "Game-" prefix
  - Game-Catalogue-Sources-List-Screen (needs a Next for Import context)

# POC TODOs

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

## Implement DANGER ZONE group on Now Playing screen

Spec: `Load64-wiki/screens/now-playing/Now-Playing-Screen.md`, `Load64-wiki/User-Experience.md` (Menu Groups section).

- Remove the `[Quit Game]` CTA from the TOP BAR entirely. The top bar now has no CTAs and is non-focusable.
- Add a `DANGER ZONE` group at the bottom of the ACTIONS list, below `Take snapshot`, containing a single item: `Quit Game`.
- The DANGER ZONE group header and `Quit Game` item are rendered with the DANGER ZONE visual treatment (e.g. red or warning colour), consistent with the treatment already applied on the Admin Hub and Game Management screens.
- `Quit Game` opens a confirmation overlay (`No` is the default selection). On `Yes`, VICE closes and the user returns to the screen the game was launched from (Game Carousel or Game Details).
- Escape does not navigate back from the Now Playing screen — the only exit path remains `Quit Game` in the DANGER ZONE group.

No seed data or store changes are required.

---

## Update carousel bottom bar launch action format

Spec: `Load64-wiki/screens/carousel/Game-Carousel-Screen.md`.

Update the `buildLaunchActions` function in `src/screens/carousel/game-carousel/GameCarouselScreen.tsx` to use the new format for available launch actions shown in the bottom bar.

### New format rules

The bottom bar shows a `◆`-separated list of launch actions. Each action uses the format:

```
<Action>: <controller input> or <keyboard shortcut>
```

For example: `Load: B or CTRL+Enter ◆ Continue: Y or Shift+Enter`

Controller input rules:
- Use the canonical control name (the name from the Controls list, e.g. Button South maps to `A`).
- If a controller is connected but not configured, use the canonical button name.
- If multiple controllers are connected, use the first controller.
- If no controller is connected, omit the controller input entirely (show only the keyboard shortcut, e.g. `Load: CTRL+Enter`).

Keyboard shortcut rules:
- Quickstart is OS-dependent: `Option+Enter` on Apple, `Alt+Enter` on Microsoft and Linux. For the POC, detect the platform via `navigator.platform` or `navigator.userAgent` and show the appropriate shortcut.
- Load: `CTRL+Enter`
- Continue: `Shift+Enter`

The current POC uses the old format `Action (Controller | Keyboard)` — replace it with `Action: Controller or Keyboard` throughout. No other screens are affected. No seed data or store changes are required.
