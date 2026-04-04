## Primary Purpose

View, add, and remove external ID associations for a game.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – External IDs                                  [Add]  [Back]  │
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

If no external IDs have been linked:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – External IDs                                  [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  No external IDs linked. Select Add to link this game to an external source. │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If all supported sources are already associated, [Add] is not shown:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – External IDs                                         [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
```

### TOP BAR

**Focusable:** [Add] and [Back] CTAs (when present)<br/>
**Interactive:** [Add] and [Back] CTAs (when present)<br/>
**Purpose:** Identify the game and provide access to adding external IDs<br/>

### [Add] CTA

Navigates to the [Import External ID screen](Import-External-ID-Screen). Only shown when at least one supported source is not yet associated with this game.

### [Back] CTA

Returns to the previous screen.

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by source name<br/>
**Purpose:** View current external IDs and select one to re-import from<br/>

Each row shows the source name and ID (e.g. `MobyGames: 1234`).

Selecting a row navigates to the [Game Info screen](Game-Info-Screen) in import mode for that source, allowing a re-import without re-entering the source and ID.

### Context Menu

| Action | Behaviour                                                              |
|--------|------------------------------------------------------------------------|
| Remove | Opens a confirmation overlay before removing the focused association   |

Remove confirmation overlay:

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

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after removing an external ID<br/>

After removing an external ID:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Source>: <Id> removed                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```
