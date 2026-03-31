## Primary Purpose

Get players into their chosen game with minimal friction.

## Secondary Purpose

- Navigate to Game Details for more information and options

The Game Carousel is controller friendly and keyboard efficient. The active list is selected on the prior [Start screen](Start-Screen).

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
│  │  Box   │     │  Box   │      │   Box    │      │  Box   │     │  Box   │  │
│  │ Cover  │     │ Cover  │      │  Cover   │      │ Cover  │     │ Cover  │  │
│  │        │     │        │      │          │      │        │     │        │  │
│  └────────┘     └────────┘      │          │      └────────┘     └────────┘  │
│                                 └──────────┘                                 │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Title> - <Publisher> - <Year>: <Launch options or blocking reason>         │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display the active list name<br/>

### CAROUSEL

**Type:** Horizontal scrolling carousel<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Constraints:** Single selection; loops infinitely in both directions; centred game rendered larger<br/>
**Order:** Alphabetically by sort title within sections (0-9 → A → B → … → Z → wrap)<br/>
**Purpose:** Browse and select games<br/>

The carousel renders the active list selected on the [Start screen](Start-Screen). The centred game is the current selection and is rendered slightly larger for emphasis.

The user can always proceed from the carousel to the Game Details screen, even for unlaunchable games. Direct launch actions (Quickstart, Load ROM, Continue) may also be available from the carousel. If the requested launch option is unavailable, navigation is prevented and the reason displayed in the bottom bar.

For game navigation see [Game List Navigation](Game-List-Navigation).

Launch controls:

| Controller   | Keyboard           | Behaviour                                      |
|--------------|--------------------|------------------------------------------------|
| Button South | Enter              | Open Game Details screen                       |
| Button East  | (Alt/Option)+Enter | Launch Quickstart                              |
| Button West  | Ctrl+Enter         | Launch default ROM                             |
| Button North | Shift+Enter        | Continue (most recent non-quickstart snapshot) |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display metadata for the selected game, available launch options, or the reason a game is unlaunchable<br/>

The bottom bar shows the game's title, publisher, and year, followed by available launch options or a blocking reason. Long values are truncated per the standard truncation behaviour defined in [UX Principles](UX-Principles).

## Launchable Games

Launchable games show the available direct launch actions in the bottom bar.

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Title> - <Publisher> - <Year>: <Available Options>                         │
└──────────────────────────────────────────────────────────────────────────────┘
```

Modified Enter combinations execute direct launch actions from the carousel. If the requested launch option is unavailable (missing ROM, no save, no quickstart snapshot), do not navigate — display a clear message in the bottom bar.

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

Enter still opens Game Details for unlaunchable games. Direct launch actions are blocked.
