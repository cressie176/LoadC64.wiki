## Primary Purpose

Get players into their chosen game with minimal friction.

## Secondary Purpose

- Navigate to Game Details for more information and options

The Game Carousel is controller friendly and keyboard efficient. Single character keys (0--9, A--Z) are reserved exclusively for alphabetical jump. The active list is selected on the prior List Selection screen. Back/Escape returns to the List Selection screen.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <List Name>                                                                 │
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

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display the active list name<br/>

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display metadata for selected game, status messages, or error messages<br/>

The bottom bar details for the currently selected game:

- Title (truncated after 20 characters, indicated via an ellipsis)
- Publisher (truncated after 20 characters, indicated via an ellipsis)
- Year (no truncation)
- Context Aware Message (no truncation)

### CAROUSEL

**Type:** Horizontal scrolling carousel<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Constraints:** Single selection; loops infinitely in both directions; centred game rendered larger<br/>
**Order:** Alphabetically by sort title within sections (0-9 → A → B → … → Z → wrap)<br/>
**Purpose:** Browse and select games<br/>

The carousel renders the active list selected on the prior List Selection screen. The centred game is the current selection and is rendered slightly larger for emphasis.

The user can always proceed from the carousel to the Game Details screen, even for unlaunchable games. Direct launch actions (Quickstart, Load ROM, Continue) may also be available from the carousel. If the requested launch option is unavailable, navigation is prevented and the reason displayed in the bottom bar.

For game navigation, section jumping, and alphabetical jump see [Game List Navigation](Game-List-Navigation).

Launch controls:

| Controller   | Keyboard           | Behaviour                              |
|--------------|--------------------|----------------------------------------|
| Button South | Enter              | Open Game Details screen               |
| Button East  | (Alt/Option)+Enter | Launch Quickstart                      |
| Button West  | Ctrl+Enter         | Launch default ROM                     |
| Button North | Shift+Enter        | Launch most recent autosave (Continue) |

## Launchable Games

Launchable games show the available direct launch actions (Quickstart, Load ROM, Continue) in the bottom bar.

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
- Box cover transparency, darkening, blurring, etc
- Bottom bar displays the blocking reason

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Title> - <Publisher> - <Year>: <Reason>                                    │
└──────────────────────────────────────────────────────────────────────────────┘
```

- Direct launch actions are blocked
- Button South / Enter still opens Game Details
