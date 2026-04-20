## Primary Purpose

Review discovered games, select which to import, and begin the per-game import flow.

## Main Screen Design

### New games only

Shown when all discovered games are new to the library. No tab bar is shown — the list occupies the full available height.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > Discover                         [Import <n> Games]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  GAME LIST                                                                   │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  [Select All]  [Select None]                                           │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │    Title                              Publisher               Year     │  │
│  │  ────────────────────────────────────────────────────────────────────  │  │
│  │    ✓  Bubble Bobble                      Firebird                1987  │  │
│  │    ✓  Commando                           Elite Systems           1985  │  │
│  │    ✓  Montezuma's Revenge                Parker Brothers         1984  │  │
│  │    ✓  The Last Ninja                     System 3                1987  │  │
│  │    ✓  Turrican                           Rainbow Arts            1990  │  │
│  │    ✓  Wizball                            Ocean                   1987  │  │
│  │    ✓  game-tape2                         —                          —  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  42 of 42 selected                                                           │
└──────────────────────────────────────────────────────────────────────────────┘
```

### New and already-imported games — New tab active

Shown when the source contains both new and already-imported games. A tab bar appears at the top of the list. The New tab is active by default. Left/Right switches between tabs.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > Discover                         [Import <n> Games]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  GAME LIST                                                                   │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  [ New (42) ]  Already Imported (25)                                   │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │  [Select All]  [Select None]                                           │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │    Title                              Publisher               Year     │  │
│  │  ────────────────────────────────────────────────────────────────────  │  │
│  │    ✓  Bubble Bobble                      Firebird                1987  │  │
│  │    ✓  The Last Ninja                     System 3                1987  │  │
│  │    ✓  Turrican                           Rainbow Arts            1990  │  │
│  │    ✓  Wizball                            Ocean                   1987  │  │
│  │    …                                                                   │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  42 of 67 selected                                                           │
└──────────────────────────────────────────────────────────────────────────────┘
```

### New and already-imported games — Already Imported tab active

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > Discover                         [Import <n> Games]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  GAME LIST                                                                   │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  New (42)  [ Already Imported (25) ]                                   │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │  [Select All]  [Select None]                                           │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │    Title                              Publisher               Year     │  │
│  │  ────────────────────────────────────────────────────────────────────  │  │
│  │    —  International Soccer               Commodore               1983  │  │
│  │    —  Jet Set Willy                      Software Projects       1984  │  │
│  │    —  Paradroid                          Hewson                  1985  │  │
│  │    …                                                                   │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  42 of 67 selected                                                           │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Already-imported games only

Shown when every discovered game is already in the library. No tab bar is shown. All games are deselected by default; the bottom bar signals that nothing new was found.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > Discover                         [Import <n> Games]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  GAME LIST                                                                   │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  [Select All]  [Select None]                                           │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │    Title                              Publisher               Year     │  │
│  │  ────────────────────────────────────────────────────────────────────  │  │
│  │    —  International Soccer               Commodore               1983  │  │
│  │    —  Jet Set Willy                      Software Projects       1984  │  │
│  │    —  Paradroid                          Hewson                  1985  │  │
│  │    …                                                                   │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Nothing new to import.                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```

[Import N Games] is shown but disabled until the user selects at least one game.

### Nothing to import

Shown when no ROM files were found at the source path.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > Discover                                             [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Nothing to import.                                                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

[Import N Games] is not shown.

## TOP BAR

**Focusable:** [Import N Games] and [Back] CTAs (games found); [Back] CTA only (nothing to import)<br/>
**Interactive:** [Import N Games] and [Back] CTAs (games found); [Back] CTA only (nothing to import)<br/>
**Purpose:** Identify the current screen and provide the import action<br/>

### [Back] CTA

Returns to the [Import Games screen](Import-Games-Screen).

### [Import N Games] CTA

Shown whenever at least one game was discovered (including the already-imported-only state). Disabled until discovery is complete and at least one game is selected.

The label reflects the current selection count across both tabs: `[Import 42 Games]`. When exactly one game is selected the label reads `[Import 1 Game]`. When no games are selected the label reads `[Import 0 Games]` and the CTA is disabled.

Begins the sequential per-game import flow, starting with the first selected game on the [Import Candidate screen](Import-Candidate-Screen). New games are processed before already-imported games. Within each group, games are processed in alphabetical order. Deselected games are skipped entirely. When all selected games have been imported, returns to the [Import Games screen](Import-Games-Screen).

## GAME LIST

**Type:** Multi-selection vertical list with optional tab bar<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by title within each tab<br/>
**Purpose:** Show all discovered games and allow the user to choose which to import<br/>

The tab bar appears only when there are both new and already-imported games. When only one category is present, the tab bar is omitted and the list is shown directly.

### Tab bar

| Controller  | Keyboard | Behaviour                  |
|-------------|----------|----------------------------|
| D-Pad Left  | Left     | Switch to New tab          |
| D-Pad Right | Right    | Switch to Already Imported tab |

The active tab is visually distinguished (e.g. highlighted or underlined). The inactive tab label is shown without decoration. Switching tabs does not affect selections — games remain selected or deselected regardless of which tab is visible.

### Selection controls

[Select All] and [Select None] appear below the tab bar (or at the top of the list when there is no tab bar). They are scoped to the currently visible tab.

### Game rows

Each row shows:

- A checkbox indicator: `✓` (selected) or `—` (deselected)
- Title — for recognised games, from the LoadC64 Catalogue; for unrecognised games, derived from the filename (see [Import Candidate screen](Import-Candidate-Screen))
- Publisher — from the LoadC64 Catalogue, or `—` if unrecognised
- Year — from the LoadC64 Catalogue, or `—` if unrecognised

Activating a row toggles its selection.

The list populates incrementally as discovery progresses. Games appear in their tab as their ROMSet ID is computed and matched against the library. The [Import N Games] CTA is disabled until discovery is complete.

The list scrolls vertically. There is no pagination.

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display the current selection count or a status message<br/>

The selection count covers both tabs combined:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  42 of 67 selected                                                           │
└──────────────────────────────────────────────────────────────────────────────┘
```

When all discovered games are already imported (none new):

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Nothing new to import.                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no ROM files were found:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Nothing to import.                                                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Behaviour

- New games are pre-selected on arrival; already-imported games are deselected.
- When both new and already-imported games are present, the New tab is active by default.
- The tab bar is not shown when only one category of game is present.
- [Select All] and [Select None] are scoped to the currently visible tab.
- The selection count in the bottom bar and the [Import N Games] label reflect the total across both tabs and update immediately when the user toggles a row or uses a selection control.
- If an already-imported game is selected and imported, the existing library record is updated (upserted) rather than duplicated. The ROMSet ID is the stable key used to identify the existing record.
- The list populates incrementally during discovery. The [Import N Games] CTA is disabled until discovery is complete.
- Returning from a cancelled per-game import resumes from the next unprocessed selected game.
- When all selected games have been imported or skipped, returns to the [Import Games screen](Import-Games-Screen).
