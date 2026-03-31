## Primary Purpose

Navigate to the general controls or player-specific controls for a game, and manage the number of players.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Controls                      [Add Player]  [Remove Player]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > General Controls                                                     │  │
│  │   Player 1                                                             │  │
│  │   Player 2                                                             │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Add Player] and [Remove Player] CTAs only<br/>
**Interactive:** [Add Player] and [Remove Player] CTAs only<br/>
**Purpose:** Display the game name and provide actions to add and remove players<br/>

[Remove Player] is disabled unless the last player row is focused.

### [Add Player] CTA

Adds the next player by cloning Player 1's control definitions. The new player's controls can then be edited independently. Navigates to the [Game Player Control List screen](Game-Player-Control-List-Screen) for the new player immediately after creation.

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

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** General Controls first, then Player 1, Player 2, etc.<br/>
**Purpose:** Navigate to controls for each player or the general controls<br/>

General Controls is always present. Player rows depend on the game's import defaults — a demo or keyboard-only game may have no players initially, though players can be added manually at any time.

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
