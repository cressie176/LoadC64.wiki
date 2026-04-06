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

In standard mode the title is `<Game Title> > Sources`. In import mode the title is `Import Games > <Title> > Sources`. See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

### Import mode

Reached from [Import Summary screen](Import-Summary-Screen) via [Manage Sources].

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Sources                             [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
```

### [Add] CTA

Navigates to the [Game Catalogue Source Add screen](Game-Catalogue-Source-Add-Screen). Only shown when at least one supported catalogue is not yet linked to this game.

### [Back] CTA

Returns to the previous screen.

## LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by catalogue name<br/>
**Purpose:** View current catalogue sources and fetch metadata and media from a selected catalogue<br/>

Each row shows the catalogue name and linked ID (e.g. `GameBase64: 243`).

Selecting a row navigates to the [Game Info Edit screen](Game-Info-Edit-Screen) in import mode for that catalogue, allowing metadata and media to be fetched without re-entering the catalogue and ID.

### Context Menu

| Action | Behaviour                                                                                                               |
|--------|-------------------------------------------------------------------------------------------------------------------------|
| Fetch  | Fetch metadata and media from this catalogue, then navigate to the [Game Info Edit screen](Game-Info-Edit-Screen) in import mode |
| Remove | Opens a confirmation overlay before removing the focused catalogue link                                                 |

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
│  <Source>  removed                                                           │
└──────────────────────────────────────────────────────────────────────────────┘
```
