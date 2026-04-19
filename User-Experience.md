## Overview

This document defines general user experience principles and standards that apply across all LoadC64 screens and interfaces.

## Documentation Notation

Throughout this documentation, the following notation conventions are used:

- **CAPITALS** - Screen names, regions, and UI annotations (e.g., CAROUSEL SCREEN, GAMES LIST)
- **&lt;angle brackets&gt;** - Placeholder text to be replaced with actual values (e.g., <Compilation Name>, <timestamp>)
- **regular text** - Literal text that appears in the UI (e.g., Add to Favourites)
- **[Call To Action]** - A call to action. The literal text used may differ.

Examples:
- `GAME DETAILS SCREEN` - Refers to the screen itself
- `<Compilation Name>` - Dynamic compilation name, e.g. "All Games", "Favourites", "Platform Games"
- `[Manage]` - A call to action component, e.g. a button. The CTA label may be different to the CTA name, or even an icon.
- `Add to Favourites` - Exact text shown in a menu item


## Source Format

Several screens display a `<Source>` placeholder in their title bar, identifying which third-party catalogue entry the current import step relates to. The format is:

```
<Catalogue Name>: <Catalogue Entry ID>
```

For example: `GameBase64: 243` or `MobyGames: 1234`.

Note: always include a space after the colon. `GameBase64:243` (no space) is not correct.

This appears in titles such as `Import – Game Details - <Source>` and `Import – <Slot Name> - <Source>`.

## Date and Time Display

All timestamps must be displayed in the user's local timezone as determined by the operating system.

- Dates should use a concise format appropriate for the locale (e.g., "12 Feb 2026" or "Feb 12, 2026").
- Times should include hours and minutes in 24-hour or 12-hour format based on system locale preferences.
- ISO 8601 UTC timestamps are stored internally but never shown to the user.


## Controller-First Design

LoadC64 is designed for controller-first interaction, but must still work well on a desktop.

- All navigation and actions must be accessible via controller.
- Focus states must be clear and unambiguous.
- Only one focus region is active at any time per screen.


## Error and Status Messaging

- Error messages should be clear, actionable, and displayed in a consistent location.
- Blocking errors take priority over non-blocking warnings.
- Status information should be informative but never cluttering.
- Errors should suggest remediation paths where possible (e.g., "Use Manage to repair this game").


## Visual Hierarchy

- Primary actions should be immediately obvious.
- Secondary information should be available without cluttering the main interface.
- Preview images and metadata should support decision-making without requiring interaction.


## Menu Groups

Navigation menus with 6 or more selectable items should be organised into named groups to reduce cognitive load. Groups apply to flat navigation lists such as the Admin Hub and Game Management screen.

### When to group

- Apply grouping when a menu has 6 or more selectable items.
- Groups must have a meaningful shared theme. Do not create groups purely for visual symmetry.
- A single-item group is acceptable when that item is clearly distinct from all others (e.g. a destructive or system-level action).

### Group headers

- Group headers are rendered in ALL CAPS and are visually distinct from selectable items (e.g. smaller text, muted colour, or a different weight). The exact treatment is an implementation decision but must be applied consistently.
- Group headers are non-selectable. Directional navigation skips them.

### DANGER ZONE group

Destructive or irreversible actions (e.g. Delete Game, Quit LoadC64) must be placed in a group named **DANGER ZONE**, always as the last group in the menu. This group header is rendered with a distinct visual treatment — for example, in red or a warning colour — to make the destructive nature immediately obvious. The exact colour and styling are an implementation decision but must be applied consistently across all screens that use this group.

### Group names in use

| Screen          | Groups                                                             |
|-----------------|--------------------------------------------------------------------|
| Admin Hub       | SYSTEM CONFIGURATION, GAMING CONFIGURATION, TOOLS, DANGER ZONE    |
| Game Management | GAME, MEDIA, CONFIGURATION, DANGER ZONE                            |
| Now Playing     | DANGER ZONE                                                        |


## Inherited Items

Several entities in LoadC64 support inheritance, where a child owner's configuration is supplemented by values from a parent owner. The two cases are:

- **Controller → Controller Family**: a controller device inherits control mappings and environment variables from its assigned family. The controller can define its own values that take precedence, but unmapped or unset items fall back to the family.
- **Launch Configuration → Profiles**: a game's launch configuration inherits autosave schedules, controller mappings, VICE arguments, key mappings, and environment variables from one or more profiles applied in order.

In list screens that display a mix of owned and inherited items (such as the Control List screen and Environment Variable List screen), inherited rows must be visually distinct from owned rows so the user can immediately tell which items belong to the current owner and which are coming from a parent.

The exact visual treatment is an implementation decision, but must be consistent across all such screens. Suitable approaches include:

- Rendering inherited rows in italics
- Rendering inherited rows in a muted or secondary colour
- Showing a distinct icon or prefix on inherited rows

Whichever treatment is chosen, it must be applied uniformly so users learn the convention once and can rely on it everywhere.

Inherited rows are read-only within the context of the current owner. Selecting an inherited row opens the editor pre-populated with the parent's values, allowing the user to create a local definition that overrides the inherited value. The bottom bar displays a hint when an inherited row is focused explaining this behaviour.

## List Header Rows

Every multi-column list must include a header row as the first row of the list, followed by a separator line. The header row labels each column and must be present in all state variants of the list, including empty states where the list body contains only a single row.

## List Column Alignment

- Text columns are left-aligned.
- Icon columns (✓, ✗, etc) are right aligned.
- Numeric columns are right-aligned.

## List Column Headings and Values

Column headings should describe the value fully so that the value itself can be presented without a unit or suffix. For example, a heading of `Number of Games` with values `5`, `2`, `0` is preferred over a heading of `Games` with values `5 games`, `2 games`, `0 games`. The word "games" should not appear in both the heading and the value.

Use `Number of <Thing>` as the heading when space allows. Where space is tight, an abbreviated heading is acceptable as long as the value remains a bare number.

The `#` sign may be used as a column heading to indicate a row number or count, but this is uncommon and should only be used where the meaning is immediately obvious from context.

## Text Truncation

When a text value is too long to fit in its allocated column or region, it must be truncated to fit the available width with a trailing ellipsis (`…`). Truncation is applied at render time based on the actual available width and must never cause layout overflow or wrapping.

This applies to all multi-column list rows throughout the application, including game titles, publisher names, variable names, variable values, control names, and profile names.

Columns within a row share the available width. Where multiple columns are present, the allocation of width between columns should prioritise the most important information. The exact allocation is an implementation decision and may vary by screen.

## Navigation Consistency

- Back/Escape always returns to the previous screen or closes the current sub-view.
- Confirmation actions use A/Select consistently.
- Directional navigation (Up/Down/Left/Right) should behave predictably within each screen context.


## CTA Controls

The control type used to implement a CTA depends on what it does:

| CTA type | Control | Rationale |
|----------|---------|-----------|
| Top bar CTA that navigates to a screen | Nav bar link | Represents a navigation destination |
| Top bar CTA that opens an overlay, triggers an action, or switches mode | Button | Does not navigate; produces an in-place effect |
| Form-area CTA (`[Save]`, `[Cancel]`, etc.) | Button | Acts within a form context |


## Screen Titles

Screen titles follow a breadcrumb pattern that shows the user where they are in the navigation hierarchy. The breadcrumb uses ` > ` as the separator between segments.

### Breadcrumb segments

Each segment in the breadcrumb is one of:

- A **screen title** — the name of the screen (e.g. `Profiles`, `ROMs`, `Controls`)
- An **entity name** — the name, title, or label of the current entity (e.g. `The Last Ninja`, `Multiplayer`)
- An **action** — an imperative word describing what the user is doing at this node (e.g. `Add`, `Rename`, `Discover`)

### Omitting purely navigational screens

Screens whose sole purpose is to present a navigation menu — with no content of their own — are **purely navigational**. Their screen title is omitted from the breadcrumb unless they are the only segment (i.e. the screen has no meaningful parent to show instead).

The purely navigational screens are:

- **Admin Hub** — omit from children's breadcrumbs (e.g. `Profiles` not `Admin > Profiles`); shown as `Admin` when it is the only segment
- **Game Management** — omit from children's breadcrumbs (e.g. `<Game Title> > Game Details` not `<Game Title> > Manage > Game Details`)

### Rules

- **Use full breadcrumbs.** Each screen title includes all non-omitted ancestor segments separated by ` > `, e.g. `Compilations > <Compilation Name> > Add Games`.
- **Edit screens name the item being edited**, not the word "Edit" (e.g. `Profiles > Multiplayer`, not `Profiles > Multiplayer > Edit`). The screen's form content makes the edit context self-evident.
- **Add screens end with an imperative action** because there is no existing item to name (e.g. `Profiles > Add`).

### Examples

| Situation | Title |
|-----------|-------|
| Admin Hub (only node) | `Admin` |
| Profiles list (Admin omitted) | `Profiles` |
| Profile detail | `Profiles > Multiplayer` |
| Profile rename | `Profiles > Multiplayer ` |
| Profile add | `Profiles > Add ` |
| Game details (launched from carousel) | `<Game Title>` |
| Game details edit (Game Management omitted) | `<Game Title> > Game Details` |
| Game ROM add | `<Game Title> > ROMs > Add` |
| Import per-game controls step | `Import Games > <Game Title> > Controls` |


## General Navigation

LoadC64 has a consistent navigation model across all screens. The rules below apply everywhere unless a screen explicitly documents an exception.

### Lists

| Controller | Keyboard | Behaviour              |
|------------|----------|------------------------|
| D-Pad Up   | Up       | Move to previous item  |
| D-Pad Down | Down     | Move to next item      |
| A / Select | Enter    | Activate focused item  |

Lists are navigated exclusively with directional keys. Tab must never cycle through list items.

### Back / Escape

| Controller | Keyboard | Behaviour                                                       |
|------------|----------|-----------------------------------------------------------------|
| Back       | Escape   | Return to previous screen, or close current overlay or sub-view |

Escape (keyboard) and Back (controller) behave identically. The navigation hierarchy forms a predictable stack — forward navigation moves down the tree, backward navigation moves up:

```
CAROUSEL SCREEN
  │
  ├─ (Enter / SELECT GAME) ────────────────> GAME DETAILS SCREEN
  │                                                │
  │                                                ├─ (Manage ACTION) ───> MANAGE GAME SCREEN
  │                                                │                             │
  │                                                │  <───── (Escape / Back) ────┘
  │  <─────────────────────── (Escape / Back) ─────┘
  │
  ├─ ([Manage] CTA) ───────────────────────> MANAGE OVERLAY (modal)
  │  <──────────────────────── (Escape / Back or action complete) ──────────────┘
  │         │
  │         └─ (Move / Copy) ──────────────> LIST PICKER SUB-VIEW
  │            <──────────────────────────── (Escape / Back or confirm) ────────┘
  │
  └─ ([Admin] CTA) ────────────────────────> ADMIN HUB SCREEN
     <──────────────────────── (Escape / Back) ────────────────────────────────┘
           │
           └─ (Quit LoadC64) ──────────────> EXIT APPLICATION
```

Rules:

- Escape/Back never skips screens in the navigation stack
- Overlays always close before navigating to the previous screen
- Escape does nothing on the Carousel — it is the root screen
- Quitting the application is done via the Quit LoadC64 action in the Admin Hub
- Sub-views return to their parent view with focus restored
- When returning to a list screen, the previously selected item is restored so the user does not lose their position

### In-Screen Navigation Principle

Two complementary bindings govern all in-screen navigation:

- **Tab / Shift+Tab** — jump between focus regions
- **Arrow keys / D-Pad** — navigate between interactive items within the active region

This principle applies everywhere. Tab never moves within a region; arrow keys never jump between regions.

### Focus Regions

Every screen defines its own set of focus regions. The default regions are:

- **Primary Content** — the main list, form, or carousel
- **Top Bar** — the top-bar CTAs

Some screens subdivide the primary content into multiple regions (e.g. a filter panel alongside a list). When a screen does this, its specification defines the regions and their Tab order explicitly.

### Tab

Tab moves focus between regions. It never cycles through individual list items, form fields, or CTAs within a region.

| Keyboard  | Behaviour                                  |
|-----------|--------------------------------------------|
| Tab       | Move focus forward to the next region      |
| Shift+Tab | Move focus backward to the previous region |

**Entry focus:** On entering a screen, focus always lands on the primary content region, not on the top-bar CTAs.

**Focus landing position:** When Tab moves focus into a region, it lands on a specific item within that region:

- **Top Bar** — focus lands on the leftmost CTA
- **Any other region** — focus lands on the first interactive element (first list item, first form field, etc.)

**Default Tab order:** Primary content first, then top bar. Shift+Tab reverses this. Focus wraps — tabbing past the last region returns to the first. Screens with additional regions define their own Tab order in their specification.

Every screen except the Carousel has at least one top-bar CTA ([Back]) so Tab always reaches the top bar.

### Forms

A form is a focus region containing fields (text inputs, checkboxes, selects) and its own CTAs (e.g. [Save], [Cancel]). The form CTAs are part of the same region as the fields — they are not a separate Tab stop.

Within a form region, Up/Down navigates between all interactive elements in order: fields and CTAs alike. Tab exits the form region entirely and moves to the next region (typically the top bar).

When a form includes a [Cancel] CTA, the top bar must not include a [Back] CTA. [Cancel] is the sole way to leave without committing. This keeps exit behaviour consistent: the user always uses the same control regardless of whether they are using a controller or a keyboard.

### Text Inputs

When a text input is active:

| Controller | Keyboard | Behaviour         |
|------------|----------|-------------------|
| A / Select | Enter    | Save and return   |
| Back       | Escape   | Cancel and return |

The keyboard shortcuts Enter (save) and Escape (cancel) mirror the controller bindings and are always available in text input contexts.

### Keyboard Navigation

LoadC64 supports keyboard input as a full alternative to controller navigation. Single character keys (0–9, A–Z) are reserved for alphabetical jump on the Game Carousel and must not be used for navigation on other screens.

### Game List Navigation

Game list navigation defines how the user moves through games on the Game Carousel and compilation screens (Compilation Details, Compilation Membership). The two contexts share most navigation behaviours but differ in layout — the carousel scrolls horizontally, compilation screens scroll vertically.

#### Carousel (horizontal)

| Controller            | Keyboard    | Behaviour                                                    |
|-----------------------|-------------|--------------------------------------------------------------|
| D-Pad Left            | Left Arrow  | Move to previous game                                        |
| D-Pad Right           | Right Arrow | Move to next game                                            |
| Left Thumbstick Left  | —           | Move to previous game; speed proportional to axis deflection |
| Left Thumbstick Right | —           | Move to next game; speed proportional to axis deflection     |

#### Compilation screens (vertical)

| Controller           | Keyboard   | Behaviour                                                    |
|----------------------|------------|--------------------------------------------------------------|
| D-Pad Up             | Up Arrow   | Move to previous game                                        |
| D-Pad Down           | Down Arrow | Move to next game                                            |
| Left Thumbstick Up   | —          | Move to previous game; speed proportional to axis deflection |
| Left Thumbstick Down | —          | Move to next game; speed proportional to axis deflection     |

#### Section Navigation

Games are grouped into sections by the first character of their sort title: `0–9`, then `A` through `Z`.

| Controller     | Keyboard  | Behaviour                                                  |
|----------------|-----------|------------------------------------------------------------|
| Left Shoulder  | Page Up   | Jump to first game in the previous section                 |
| Right Shoulder | Page Down | Jump to first game in the next section                     |

Single character keys jump directly to a section:

| Keyboard | Behaviour                                                   |
|----------|-------------------------------------------------------------|
| A–Z      | Jump to first game whose sort title starts with that letter |
| 0–9      | Jump to first game whose sort title starts with that digit  |

#### Thumbstick Speed Scaling

Left thumbstick navigation scales with axis deflection:

- Small deflection — slow, one game at a time
- Full deflection — fast continuous scroll

This allows both precise single-step movement and rapid traversal of large libraries without requiring multiple button presses.

#### Context Summary

| Feature                    | Carousel | Compilation |
|----------------------------|----------|-------------|
| D-Pad Left / Right         | Game     | —           |
| D-Pad Up / Down            | Section  | Game        |
| Left Thumbstick Left/Right | Game     | —           |
| Left Thumbstick Up/Down    | —        | Game        |
| Shoulder / Page            | Section  | Section     |
| A–Z / 0–9 jump             | ✓        | ✓           |


## Controller Navigation

This section defines how controller buttons interact with lists, context menus, and top-bar CTAs across all screens. These bindings apply everywhere unless a screen explicitly documents an exception.

### Focus Regions and Top-Bar CTAs

| Controller   | Keyboard | Behaviour                                                                             |
|--------------|----------|---------------------------------------------------------------------------------------|
| Button North | Tab      | Cycle focus forward to the next region (primary content → top bar → primary content) |
| D-Pad Left   | Left     | Move focus to the previous CTA within the top bar (when focus is in top bar)         |
| D-Pad Right  | Right    | Move focus to the next CTA within the top bar (when focus is in top bar)             |
| Button South | Enter    | Activate the focused top-bar CTA (when focus is in top bar)                          |

On entering a screen, focus lands on the primary content region, not the top bar.

### Context Menu

| Controller   | Keyboard | Behaviour                                                               |
|--------------|----------|-------------------------------------------------------------------------|
| Button West  | —        | Open the context menu for the focused item; or close it if already open |
| D-Pad Up     | Up       | Move to the previous context menu item (when context menu is open)     |
| D-Pad Down   | Down     | Move to the next context menu item (when context menu is open)         |
| Button South | Enter    | Activate the focused context menu item                                  |

Context menus contain actions that apply to the currently focused list item. If only one context action is available for the focused item, Button West executes it directly without showing a menu (with a confirmation overlay if the action is destructive).

### Reorder Mode

Some context menus include a Reorder action for lists where items have a user-defined order. Selecting Reorder closes the menu and places the focused item into reorder mode.

While in reorder mode:

| Controller   | Keyboard | Behaviour                            |
|--------------|----------|--------------------------------------|
| D-Pad Up     | Up       | Move the held item one position up   |
| D-Pad Down   | Down     | Move the held item one position down |
| Button South | Enter    | Confirm and place the item           |
| Back         | Escape   | Cancel reorder; discard changes      |

The held item must have a distinct visual treatment to make reorder mode unambiguous. The exact visual treatment is an implementation decision.


## Waiting and Capture States

Some screens or form fields enter a waiting state in which the user cannot interact with the UI. There are three canonical patterns, each used in a specific context.

### Pattern A — Field capture (control edit screens)

Used when the user explicitly triggers input capture on a form field (e.g. pressing [Capture] on the Event or Host Input field).

- The field displays `Waiting...` in place of its current value.
- The bottom bar displays a capture instruction.
- The entire form is non-interactive while capture is active. No other field can be focused or edited.
- The first accepted input populates the field and exits capture mode automatically, restoring normal form interaction.
- **Escape to cancel:** Escape cancels capture mode without changing the field *only* when Escape is not itself a capturable input (e.g. the Control Edit screen, which captures SDL controller events only). On screens that capture keyboard keys — where any key press including Escape is a valid input — there is no cancel mechanism. The user must press [Cancel] (form footer) to discard the whole form, or use [X] after capture completes to remove unwanted entries.

### Pattern B — Async operation (import, discovery)

Used when a background operation is running following a user action (e.g. pressing [Discover] on the Import Games screen).

- The bottom bar displays a progress message (e.g. `Discovering…`).
- The entire form or screen is non-interactive for the duration of the operation.
- Escape is non-functional. The operation runs to completion before any navigation is possible.
- On completion, the screen navigates forward or updates as specified by the screen's own behaviour.

### Pattern C — Automatic capture on entry (screenshot, snapshot)

Used when a capture is triggered automatically the moment the user navigates to a screen (e.g. Take Screenshot, Take Snapshot).

- The main content area displays `Capturing…` while the capture runs.
- The screen is fully non-interactive. No input is accepted until the capture completes.
- The transition to the next state (e.g. Review) happens immediately on completion.
- Escape is not applicable to this state. Because the capture is instantaneous, the screen always transitions before any user input can be processed.
