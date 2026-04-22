## Primary Purpose

View and manage the control assignments for a specific player in a game.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Controls > Player <n> Controls                [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CONTROLS LIST                                                               │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │   Control           Controller                    Key                  │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │ > Move Up           D-Pad Up                       —                   │  │
│  │   Move Down         D-Pad Down                     —                   │  │
│  │   Move Left         D-Pad Left                     —                   │  │
│  │   Move Right        D-Pad Right                    —                   │  │
│  │   Attack            Button South, Button West      Space               │  │
│  │   Pick Up / Drop    Button East                    —                   │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Add] and [Back] CTAs<br/>
**Interactive:** [Add] and [Back] CTAs<br/>
**Purpose:** Display the game and player, and provide access to add controls<br/>

### [Add] CTA

Navigates to the [Game Player Control Edit screen](Game-Player-Control-Edit-Screen) with empty fields.

### [Back] CTA

Returns to the previous screen.

### CONTROLS LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed (joystick action controls first in default order, then system key controls alphabetically by key label)<br/>
**Purpose:** View and edit control assignments for this player<br/>

All game controls for this player are always shown, whether assigned or not. Each row shows:
- Control description (e.g. `Move Up`, `Attack`, `Start 1 Player`)
- Controller button labels — all assigned canonical buttons comma-separated (e.g. `Button South, Button West`); shown as `—` if none
- Keyboard key label — the assigned system key if any (e.g. `F1`, `Space`); shown as `—` if none

Selecting a row opens the [Game Player Control Edit screen](Game-Player-Control-Edit-Screen) pre-populated with its current assignments.

### Context Menu

| Action | Behaviour                                                                                     |
|--------|-----------------------------------------------------------------------------------------------|
| Delete | Opens a confirmation overlay before deleting the focused control entirely — removing its definition, all controller button assignments, and any associated host key mappings. |

Delete confirmation overlay:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete <Control Name>?       │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                        |
|--------|------------------------------------------------------------------|
| Yes    | Delete the control and return focus to the list                  |
| No     | Close the overlay and return focus to the list                   |

To remove only the controller button or host key assignments while keeping the control definition, select the row and edit it via the [Game Player Control Edit screen](Game-Player-Control-Edit-Screen).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after saving or deleting a control<br/>

After adding:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Control Name> added                                                        │
└──────────────────────────────────────────────────────────────────────────────┘
```

After editing:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Control Name> saved                                                        │
└──────────────────────────────────────────────────────────────────────────────┘
```

After clearing:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Control Name> deleted                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```
