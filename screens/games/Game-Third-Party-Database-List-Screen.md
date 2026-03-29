## Primary Purpose

View, add, and remove third-party source associations for a game.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Third-party Databases                                 [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > MobyGames: 1234                                                      │  │
│  │   Gamebase64: 44354                                                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When a row is focused, [Remove] appears alongside [Add]:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Third-party Databases                       [Add]  [Remove]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > MobyGames: 1234                                                      │  │
│  │   Gamebase64: 44354                                                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no third-party database entries have been linked:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Third-party Databases                                 [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  No third-party database entries linked. Select Add to link this game to a  │
│  third-party database.                                                       │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If all supported sources are already associated, [Add] is not shown:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Third-party Databases                                        │
├──────────────────────────────────────────────────────────────────────────────┤
```

### TOP BAR

**Focusable:** [Add] and [Remove] CTAs only (when present)<br/>
**Interactive:** [Add] and [Remove] CTAs only (when present)<br/>
**Purpose:** Identify the game and provide access to adding and removing associations<br/>

### [Add] CTA

Navigates to the [Import Third Party ID screen](Import-Third-Party-ID-Screen). Only shown when at least one supported source is not yet associated with this game.

### [Remove] CTA

Only shown when a list row is focused. Opens a confirmation overlay before removing the association.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Remove <Source>: <Id>?       │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                               |
|--------|---------------------------------------------------------|
| Yes    | Remove the association and return focus to the list     |
| No     | Close the overlay and return focus to the list          |

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by source name<br/>
**Purpose:** View current third-party associations and select one to re-import from<br/>

Each row shows the source name and ID (e.g. `MobyGames: 1234`).

Selecting a row navigates to the [Game Info screen](Game-Info-Screen) in import mode for that source, allowing a re-import without re-entering the source and ID.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after removing an association<br/>

After removing an association:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Source>: <Id> removed                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```
