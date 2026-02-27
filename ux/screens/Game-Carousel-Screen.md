## Primary Purpose

Get players into their chosen game with minimal friction.

## Secondary Purpose

- Manage game list membership (add/remove from lists)
- Navigate to Game Details for more information and options

The Game Carousel is controller friendly and keyboard efficient. Single character keys (0--9, A--Z) are reserved exclusively for alphabetical jump.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <List Name>                                                       [Manage]  │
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

**Focusable:** No
**Interactive:** No
**Purpose:** Display active list name and provide access to management

Displays:
- Active list name (e.g., All Games, Favourites)
- Manage button (routes to game management)

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display metadata for selected game or error messages<br/>

The bottom bar details for the currently selected game:

- Title (truncated after 20 characters, indicated via an elipsis)
- Publisher (truncated after 20 characters, indicated via an elipsis)
- Year (no truncation)
- Context Aware Message (no trunction)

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

## Context Menu Sub-View

The carousel supports lightweight list management via a context menu anchored Manage action

### Layout

The menu overlays the carousel without replacing it. Focus moves into the menu; the carousel beneath is inactive.
TODO: Decide whether this should be a dedicated screen
TODO: Decide whether the Manage action should have an intersticial for Manage Lists and Manage Load!64. How else will the user get to the application level settings, controller configuration, profile configuration, etc.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <List Name>                                                       [Manage]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                                   CAROUSEL                                   │
│                    ┌──────────────────────────────┐                          │
│                    │ CONTEXT MENU                 │                          │
│                    │  > <Item 1>                  │                          │
│                    │    <Item 2>                  │                          │
│                    │    <Item 3>                  │                          │
│                    │    <Item 4>                  │                          │
│                    └──────────────────────────────┘                          │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Title> - <Publisher> - <Year>                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### CONTEXT MENU

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (sole focus region while open)<br/>
**Interactive:** Yes<br/>

### Content

Menu items are context-aware and adapt based on:

- The active list being viewed
- The selected game's membership in various lists

Example items when viewing All Games:

- TODO: Decide how to add the game to a list (it is not scaleable to have a menu item per list)
- TODO: Decide if adding the game closes the menu

Example items when viewing a specific list (e.g., Favourites):

- Remove from <Current List Name>
- TODO: Decide how to add the game to another list (it is not scaleable to have a menu item per list)
- TODO: Decide if removing the game closes the menu

### Navigation

| Controller  | Keyboard | Behaviour                            |
|-------------|----------|--------------------------------------|
| D-Pad Up    | Up       | Move to previous menu item           |
| D-Pad Down  | Down     | Move to next menu item               |
| A / Select  | Enter    | Activate focused item                |
| Back        | Escape   | Close menu; return focus to carousel |

Closing the menu always restores focus to the previously selected game in the carousel.

## List Membership Behaviour

Adding or removing a game from any list should provide immediate visual feedback via the bottom bar:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Title> - <Publisher> - <Year>: <Feedback>                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

- Added to <List>
- Removed from <List>

- If the list becomes empty, show an empty state

Empty state template:

{List Name} is empty\
Use the menu to add games from All

Examples:
- "Favourites is empty"
- "Recently Played is empty"
- "Multiplayer is empty"

Do not automatically switch to another list.

## State Model

The carousel state should include:

- active_list_id
- active_game_id

Derived state:

- can_launch
- has_autosave
- has_quickstart

List membership changes should deterministically update the active list without rebuilding unrelated UI state.
