## Primary Purpose

Get players into their chosen game with minimal friction.

## Secondary Purpose

- Manage game list membership (add/remove/move/copy between lists)
- Navigate to Game Details for more information and options

The Game Carousel is controller friendly and keyboard efficient. Single character keys (0--9, A--Z) are reserved exclusively for alphabetical jump.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <List Name>                                          [Manage]  [Admin]      │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                                   CAROUSEL                                   │
│                                 ┌──────────┐                                 │
│  ┌────────┐     ┌────────┐      │          │      ┌────────┐     ┌────────┐  │
│  │        │     │        │      │ SELECTED │      │        │     │        │  │
│  │  Box   │     │  Box   │      │  Box     │      │  Box   │     │  Box   │  │
│  │ Cover  │     │ Cover  │      │  Cover   │      │ Cover  │     │ Cover  │  │
│  │        │     │        │      │          │      │        │     │        │  │
│  └────────      └────────┘      │          │      └────────┘     └────────┘  │
│                                 └──────────┘                                 │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Title> - <Publisher> - <Year>: <Context Aware Message>                     │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Manage] and [Admin] CTAs only<br/>
**Interactive:** [Manage] and [Admin] CTAs only<br/>
**Purpose:** Display active list name and provide access to list management and application administration<br/>

Displays:
- Active list name (e.g., All Games, Favourites)
- [Manage] CTA (opens Manage overlay for the selected game)
- [Admin] CTA (navigates to Admin Hub screen)

Focus moves between CTAs and the carousel via Tab / Shift+Tab. The list name is display only and never focusable.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display metadata for selected game, status messages, or error messages<br/>

The bottom bar details for the currently selected game:

- Title (truncated after 20 characters, indicated via an elipsis)
- Publisher (truncated after 20 characters, indicated via an elipsis)
- Year (no truncation)
- Context Aware Message (no truncation)

Status messages from list operations (add, remove, move, copy) replace the default metadata line temporarily. Messages are truncated to available width and do not require user dismissal.

### CAROUSEL

**Type:** Horizontal scrolling carousel<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Constraints:** Single selection; loops infinitely in both directions; centred game rendered larger<br/>
**Purpose:** Browse and select games<br/>

The carousel renders a single active list. Lists are dynamic collections that games can be added to or removed from.

Initial built-in lists:

- All Games (implicit; cannot be removed)
- Favourites (user curated)

The first list is always All Games, after which lists are ordered alphabetically. The current list is selected from state, and defaults to All Games. Games are ordered alphabetically by sort title within the active list using the section model: 0-9 → A → B → ... → Z → wrap to 0-9. The centred game is the current selection and is rendered slightly larger for emphasis. The carousel loops.

The user can always proceed from the carousel to the Game Details Screen, even for unlaunchable games. Direct launch actions (Quickstart, Load ROM, Continue) may also be available from the carousel. If the requested launch option is unavailable, navigation is prevented and the reason displayed in the bottom bar.

| Controller            | Keyboard           | Behaviour                                                                 |
|-----------------------|--------------------|---------------------------------------------------------------------------|
| Left thumbstick left  | Left arrow         | Move to previous game; speed proportional to axis value or key hold duration |
| Left thumbstick right | Right arrow        | Move to next game; speed proportional to axis value or key hold duration  |
| Right thumbstick up   |                    | Move to previous list; speed proportional to axis value                   |
| Right thumbstick down |                    | Move to next list; speed proportional to axis value                       |
| D-Pad Up              | Up arrow           | Jump to next section                                                      |
| D-Pad Down            | Down arrow         | Jump to previous section                                                  |
| Right Trigger         | Page Up            | Move to next list                                                         |
| Left Trigger          | Page Down          | Move to previous list                                                     |
|                       | 0–9                | Jump to first numeric title                                               |
|                       | A–Z                | Jump to first title starting with that letter                             |
|                       | Enter              | Open Game Details screen                                                  |
|                       | (Alt/Option)+Enter | Launch Quickstart configuration                                           |
|                       | Ctrl+Enter         | Launch default ROM                                                        |
|                       | Shift+Enter        | Launch most recent autosave (Continue)                                    |

## Launchable Games

Launchable games show the available direct launch actions (Quickstart, Load ROM, Continue) in the bottom bar

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Title> - <Publisher> - <Year>: <Available Options>                         │
└──────────────────────────────────────────────────────────────────────────────┘
```
Enter always opens Game Details, even for unlaunchable games. Modified Enter combinations execute direct launch actions from the carousel. If the requested launch option is unavailable (missing ROM, no autosave file, no quickstart file), do not navigate; display a clear message in the bottom bar.

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Title> - <Publisher> - <Year>: <Reason>                                    │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Unlaunchable Games

Unlaunchable games remain visible in lists.

Visual treatment:

- "Out of Order" overlay across the box cover
- Box cover transparency, darkening, bluring, etc
- Bottom bar displays the blocking reason

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Title> - <Publisher> - <Year>: <Reason>                                    │
└──────────────────────────────────────────────────────────────────────────────┘
```

Behaviour:

- Direct launch actions are blocked
- Enter still opens Game Details

## Manage Overlay

The [Manage] CTA opens a modal overlay for the selected game in the context of the active list. Manage handles game-level list membership only. List administration (create, rename, delete) belongs in the Admin Hub.

### Layout

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <List Name>                                          [Manage]  [Admin]      │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                                   CAROUSEL                                   │
│                    ┌──────────────────────────────┐                          │
│                    │ MANAGE OVERLAY               │                          │
│                    │  > <Item 1>                  │                          │
│                    │    <Item 2>                  │                          │
│                    │    <Item 3>                  │                          │
│                    └──────────────────────────────┘                          │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Title> - <Publisher> - <Year>                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

While the overlay is open:
- The overlay is the only focus region; carousel input is suspended
- Back/Escape closes the overlay without side effects

### MANAGE OVERLAY

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (sole focus region while open)<br/>
**Interactive:** Yes<br/>

### Content

Menu items are context-aware. Only valid items for the current context are rendered.

When the selected game is **not** in the current list:

| Item               | Behaviour                                                                 |
|--------------------|---------------------------------------------------------------------------|
| Add to this list   | Adds the game to the active list. Closes overlay. Shows bottom bar status. |

When the selected game **is** in the current list:

| Item                   | Behaviour                                                                         |
|------------------------|-----------------------------------------------------------------------------------|
| Remove from this list  | Removes the game from the active list. Closes overlay. Updates carousel. Shows bottom bar status. |
| Move to another list…  | Transitions to the LIST PICKER sub-view.                                          |
| Copy to another list…  | Transitions to the LIST PICKER sub-view.                                          |

Add and Remove are mutually exclusive. Move and Copy are only shown when the game is in the current list.

### Navigation

| Controller  | Keyboard | Behaviour                            |
|-------------|----------|--------------------------------------|
| D-Pad Up    | Up       | Move to previous item                |
| D-Pad Down  | Down     | Move to next item                    |
| A / Select  | Enter    | Activate focused item                |
| Back        | Escape   | Close overlay; return focus to carousel |

### Overlay Close Rules

- Back/Escape closes the overlay without performing any action.
- After any successful action, the overlay closes automatically.
- No confirmation dialogs are shown for Add, Remove, Move, or Copy.

## List Picker Sub-View

The LIST PICKER sub-view is used by the Move and Copy actions in the Manage overlay. It replaces the overlay with a full-screen list of available target lists.

### Layout

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <List Name>                                          [Manage]  [Admin]      │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                              LIST PICKER                                     │
│                    ┌──────────────────────────────┐                          │
│                    │  > <List Name>               │                          │
│                    │    <List Name>               │                          │
│                    │    <List Name>               │                          │
│                    └──────────────────────────────┘                          │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Title> - <Publisher> - <Year>                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### LIST PICKER

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (sole focus region)<br/>
**Interactive:** Yes<br/>
**Constraints:** Shows all available lists except the current one<br/>

### Behaviour per action

**Move to another list:**
- On confirm: remove the game from the current list; add it to the selected target list.
- Return to carousel. Update carousel dataset as per Remove (move selection to nearest remaining item).
- Bottom bar message: "Moved to &lt;Target List&gt;".

**Copy to another list:**
- On confirm: add the game to the selected target list. Do not modify the current list.
- Return to carousel. Keep selection unchanged.
- Bottom bar message: "Copied to &lt;Target List&gt;".

### Navigation

| Controller  | Keyboard | Behaviour                                           |
|-------------|----------|-----------------------------------------------------|
| D-Pad Up    | Up       | Move to previous list                               |
| D-Pad Down  | Down     | Move to next list                                   |
| A / Select  | Enter    | Confirm selection; execute action; return to carousel |
| Back        | Escape   | Cancel; return to carousel without changes          |

## List Membership Behaviour

All state-changing list operations provide immediate feedback via the bottom bar. Selection management after removal:

- Remove the game from the carousel dataset.
- Move selection to the nearest remaining item (prefer next, otherwise previous).

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Title> - <Publisher> - <Year>: <Feedback>                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

Status message examples:

- Added to &lt;List Name&gt;
- Removed from &lt;List Name&gt;
- Moved to &lt;Target List&gt;
- Copied to &lt;Target List&gt;

Messages are truncated to available width and do not require user dismissal.

If the list becomes empty after a removal or move, show an empty state. Do not automatically switch to another list.

Empty state template:

&lt;List Name&gt; is empty\
Use Manage to add games from All Games

Examples:
- "Favourites is empty"
- "Recently Played is empty"
- "Multiplayer is empty"

## Quit Confirmation

Back/Escape from the Game Carousel (when no overlay or sub-view is open) does not navigate to any other screen. Instead it opens a quit confirmation modal.

### Layout

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <List Name>                                          [Manage]  [Admin]      │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                                   CAROUSEL                                   │
│                    ┌──────────────────────────────┐                          │
│                    │ Quit Load!64?                │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Title> - <Publisher> - <Year>                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### QUIT CONFIRMATION

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (sole focus region while open)<br/>
**Interactive:** Yes<br/>

While the quit modal is open:
- The modal is the only focus region; carousel input is suspended.
- Back/Escape selects No (closes modal; returns to carousel).

| Option | Behaviour                      |
|--------|--------------------------------|
| Yes    | Exit the application           |
| No     | Close the modal; return to carousel |

### Navigation

| Controller  | Keyboard | Behaviour                    |
|-------------|----------|------------------------------|
| D-Pad Up    | Up       | Move to previous option      |
| D-Pad Down  | Down     | Move to next option          |
| A / Select  | Enter    | Activate focused option      |
| Back        | Escape   | Select No; close modal       |

## State Model

The carousel state should include:

- active_list_id
- active_game_id

Derived state:

- can_launch
- has_roms
- has_autosave
- has_quickstart
