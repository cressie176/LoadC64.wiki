## Primary Purpose

View, add, and manage external source associations for a game.

## Main Screen Design

### Standard mode

Reached from the [Game Management screen](Game-Management-Screen).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Sources                                       [Add]  [Back]  │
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

### Import mode

Reached from [Import Summary screen](Import-Summary-Screen) via [Manage Sources].

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import – The Last Ninja – Sources                            [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  To import metadata and media, fetch from a source below or add a new one.  │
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

### No sources linked

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Sources                                       [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  No sources linked.                                                          │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

In import mode, the instruction text replaces the "No sources linked." message when the list is empty.

### All sources linked

When all supported sources are already associated, [Add] is not shown:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Sources                                              [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
```

## TOP BAR

**Focusable:** [Add] (when present) and [Back] CTAs<br/>
**Interactive:** [Add] (when present) and [Back] CTAs<br/>
**Purpose:** Identify the game and provide access to adding sources<br/>

In standard mode the title is `<Game Title> – Sources`. In import mode the title is `Import – <title> – Sources`, where `<title>` is the game title from the Load!64 Catalogue for recognised games, or the ROM filename for unrecognised games.

### [Add] CTA

Navigates to the [Game Add Source screen](Game-Add-Source-Screen). Only shown when at least one supported source is not yet associated with this game.

### [Back] CTA

Returns to the previous screen.

## LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by source name<br/>
**Purpose:** View current source associations and fetch metadata and media from a selected source<br/>

Each row shows the source name and linked ID (e.g. `GameBase64: 243`).

Selecting a row navigates to the [Game Info screen](Game-Info-Screen) in import mode for that source, allowing metadata and media to be fetched without re-entering the source and ID.

### Context Menu

| Action | Behaviour                                                            |
|--------|----------------------------------------------------------------------|
| Fetch  | Fetch metadata and media from this source, then navigate to the [Game Info screen](Game-Info-Screen) in import mode |
| Remove | Opens a confirmation overlay before removing the focused association |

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

| Option | Behaviour                                                           |
|--------|---------------------------------------------------------------------|
| Yes    | Remove the association and return focus to the list                 |
| No     | Close the overlay and return focus to the list                      |

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after removing a source<br/>

After removing a source:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Source>: <Id> removed                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```
