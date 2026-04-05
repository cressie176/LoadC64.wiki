## Primary Purpose

View and manage the general controls for a game.

## Secondary Purpose

General controls are machine key controls that apply regardless of player — typically meta-actions such as starting the game, pausing, or selecting options.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Controls > General Controls                   [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CONTROLS LIST                                                               │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │   Control           Controller     Key                                 │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │ > Start 1 Player    Start          F1                                  │  │
│  │   Start 2 Players   —              F2                                  │  │
│  │   Pause             —              P                                   │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no general controls have been defined:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Controls > General Controls                   [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Select Add to add a general control.                                        │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Add] and [Back] CTAs<br/>
**Interactive:** [Add] and [Back] CTAs<br/>
**Purpose:** Display the game name and provide the action to add general controls<br/>

### [Back] CTA

Returns to the previous screen.

### [Add] CTA

Navigates to the [Game General Control Edit screen](Game-General-Control-Edit-Screen) with empty fields.

### CONTROLS LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** In creation order (oldest first)<br/>
**Purpose:** View and edit general controls for this game<br/>

All general controls are always shown, whether assigned or not. Each row shows:
- Control description (e.g. `Start 1 Player`, `Pause`)
- Controller button labels — all assigned canonical buttons comma-separated; shown as `—` if none
- Keyboard key label — the assigned machine key if any; shown as `—` if none

Selecting a row opens the [Game General Control Edit screen](Game-General-Control-Edit-Screen) pre-populated with its current assignments.

### Context Menu

Since Delete is the only context action, Button West triggers the delete confirmation directly without showing a menu.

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

Deleting a control removes its definition, all controller button assignments, and any associated host key mappings.

To remove only the controller button or host key assignments while keeping the control definition, select the row and edit it via the [Game General Control Edit screen](Game-General-Control-Edit-Screen).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after saving or deleting a control<br/>

After saving:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Control Name> saved                                                        │
└──────────────────────────────────────────────────────────────────────────────┘
```

After deleting:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Control Name> deleted                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```
