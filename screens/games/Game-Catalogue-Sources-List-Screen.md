## Primary Purpose

View, add, and manage third party catalogue sources for a game.

## Main Screen Design

### Standard mode

Reached from the [Game Management screen](Game-Management-Screen).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Sources                                       [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > GameBase64: 243                                                      │  │
│  │   MobyGames: 1234                                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### No catalogues linked

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Sources                                       [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Add a source to import metadata and media.                                  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### All catalogues linked

When all supported catalogues are already linked, [Add] is not shown:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Sources                                              [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > GameBase64: 243                                                      │  │
│  │   MobyGames: 1234                                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Game Title> is linked to all supported catalogues.                         │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Add] (when present) and [Back] CTAs<br/>
**Interactive:** [Add] (when present) and [Back] CTAs<br/>
**Purpose:** Identify the game and provide access to adding catalogue sources<br/>

The title is `<Game Title> > Sources`.

### [Add] CTA

Navigates to the [Game Catalogue Source Add screen](Game-Catalogue-Source-Add-Screen). Only shown when at least one supported catalogue is not yet linked to this game.

### [Back] CTA

Returns to the previous screen.

## LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by catalogue name<br/>
**Purpose:** View and manage the catalogue sources linked to this game<br/>

Each row shows the catalogue name and linked ID (e.g. `GameBase64: 243`).

### Context Menu

| Action | Behaviour                                                            |
|--------|----------------------------------------------------------------------|
| Remove | Opens a confirmation overlay before removing the focused catalogue link |

Remove confirmation overlay:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Remove <Source>?             │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                           |
|--------|---------------------------------------------------------------------|
| Yes    | Remove the catalogue link and return focus to the list              |
| No     | Close the overlay and return focus to the list                      |

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display contextual hints and confirmation messages<br/>

When all supported catalogues are linked:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Game Title> is linked to all supported catalogues.                         │
└──────────────────────────────────────────────────────────────────────────────┘
```

After removing a catalogue link:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Source> removed                                                            │
└──────────────────────────────────────────────────────────────────────────────┘
```
