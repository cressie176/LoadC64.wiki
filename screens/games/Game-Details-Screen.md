## Primary Purpose

Launch a game with full context.

## Secondary Purpose

- Provide access to snapshot selection, management, and configuration

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title>                                    [Manage]  [Delete]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  DETAILS                                                                     │
│  ┌────────────┐                                            ┌──────────────┐  │
│  │            │  <Game Title>                              │              │  │
│  │   Cover    │  <Publisher>                               │   Screens    │  │
│  │            │  <Year>                                    │              │  │
│  │            │                                            └──────────────┘  │
│  └────────────┘                                                              │
│  <Notes>                                                                     │
│                                                                              │
│                                                                              │
│  LAUNCH                                                                      │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  [Quickstart]  [Continue]  [Load ROM]  [Load Snapshot]                 │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Sources: <Source>:<Source Id>, <Source>:<Source Id>                         │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Manage], [Delete], and [Back] CTAs<br/>
**Interactive:** [Manage], [Delete], and [Back] CTAs<br/>
**Purpose:** Display the game title and provide access to deletion and management<br/>

### [Back] CTA

Returns to the previous screen.

### [Delete] CTA

Opens a confirmation overlay before deleting the game.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete <Game Title>?         │                          │
│                    │                              │                          │
│                    │ This will permanently delete │                          │
│                    │ the game directory and all   │                          │
│                    │ its files from disk.         │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                                                                                                                |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Yes    | Delete the game directory and all its files from disk, remove the game from the database, and return to the [Game Carousel screen](Game-Carousel-Screen) |
| No     | Close the overlay and return to Game Details                                                                                                             |

### [Manage] CTA

Navigates to the [Game Management screen](Game-Management-Screen).

### DETAILS

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display game details<br/>

Shows cover thumbnail, title, publisher, year, and notes. If no notes have been entered, the notes area is left empty.

The screenshots panel cycles automatically through available screenshots in this order: Loading Screen, Title Screen, Gameplay Screen. Only screenshots that are present are shown. If no screenshots are available, the panel is left empty. See [Media](Media) for expected dimensions per slot.

### LAUNCH

**Type:** Single-selection horizontal list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed (Quickstart, Continue, Load ROM, Load Snapshot)<br/>
**Purpose:** Launch the game from a chosen starting point<br/>

All four actions are always shown. Unavailable actions are disabled.

| Action          | Available when                        | Behaviour                                                                             |
|-----------------|---------------------------------------|---------------------------------------------------------------------------------------|
| Quickstart      | Quickstart snapshot exists            | Launch VICE from the quickstart snapshot                                              |
| Continue        | At least one eligable snapshot exists | Launch VICE from the most recent non-quickstart snapshot                              |
| Load ROM        | ROM files are present                 | Launch VICE from the first ROM                                                        |
| Load Snapshot   | At least one snapshot exists          | Navigate to the [Snapshot List screen](Snapshot-List-Screen) to select any snapshot   |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display linked external IDs and contextual messages<br/>

By default, shows all external IDs linked to this game:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Sources: <Source>:<Source Id>, <Source>:<Source Id>                         │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no sources are linked, the bottom bar is empty.

When a disabled launch action is focused, the sources line is replaced with the reason:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Reason action is unavailable>                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

When ROM files are missing:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  ROM files not found. Use Manage to repair this game.                        │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Unlaunchable Games

If the game has no ROM files, Quickstart, Continue, and Load ROM are disabled. The user can still select a snapshot via Load Snapshot if snapshots exist, and can manage the game via [Manage].
