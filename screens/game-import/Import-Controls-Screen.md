## Primary Purpose

Review and configure the controls for the game being imported before completing the import.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import – Controls                    [Add Player]  [Remove Player]  [Next]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > General Controls                                                     │  │
│  │   Player 1                                                             │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Add Player], [Remove Player], and [Next] CTAs only<br/>
**Interactive:** [Add Player], [Remove Player], and [Next] CTAs only<br/>
**Purpose:** Identify the current step and provide player management and progression actions<br/>

[Remove Player] is disabled unless the last player row is focused.

### [Add Player] CTA

Adds the next player by cloning Player 1's control definitions. Navigates to the [Game Player Control List screen](Game-Player-Control-List-Screen) for the new player immediately after creation.

### [Remove Player] CTA

Only active when the last player row is focused. Opens a confirmation overlay before removing that player and all their control assignments.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Remove Player <n>?           │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                              |
|--------|------------------------------------------------------------------------|
| Yes    | Remove the player and all their controls and return focus to the list  |
| No     | Close the overlay and return focus to the list                         |

### [Next] CTA

Navigates to the [Import Summary screen](Import-Summary-Screen).

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** General Controls first, then Player 1, Player 2, etc.<br/>
**Purpose:** Navigate to controls for each player or the general controls<br/>

General Controls and Player 1 are always present.

| Row              | Behaviour                                                                            |
|------------------|--------------------------------------------------------------------------------------|
| General Controls | Navigate to the [Game General Control List screen](Game-General-Control-List-Screen) |
| Player `<n>`     | Navigate to the [Game Player Control List screen](Game-Player-Control-List-Screen)   |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after adding or removing a player<br/>

After adding a player:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Player <n> added                                                            │
└──────────────────────────────────────────────────────────────────────────────┘
```

After removing a player:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Player <n> removed                                                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Initial State

On entry, the screen is pre-populated as follows:

- **General Controls** — empty unless the ROMSet was recognised by the Load!64 online service and general controls are available for this game.
- **Player 1** — pre-populated with the six default joystick controls: Move Up (`up`), Move Down (`down`), Move Left (`left`), Move Right (`right`), Fire (`fire`), Space (`space`). If the ROMSet was recognised and player controls are available from the Load!64 online service, those are used instead of the defaults.

The user may edit, add, or remove controls before proceeding. Selecting [Next] without making changes proceeds with the pre-populated defaults.
