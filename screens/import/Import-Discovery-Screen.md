## Primary Purpose

Review discovered games, select which to import, and begin the per-game import flow.

## Main Screen Design

### New games only

Shown when all discovered games are new to the library (none already imported).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > Discover                         [Import <n> Games]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  GAME LIST                                                                   │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  NEW  (42)                                [Select All]  [Select None]  │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │       Title                              Publisher               Year  │  │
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

### New and already-imported games

Shown when the source contains both new and already-imported games. The ALREADY IMPORTED section is collapsed by default.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > Discover                         [Import <n> Games]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  GAME LIST                                                                   │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  NEW  (42)                                [Select All]  [Select None]  │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │       Title                              Publisher               Year  │  │
│  │  ────────────────────────────────────────────────────────────────────  │  │
│  │    ✓  Bubble Bobble                      Firebird                1987  │  │
│  │    ✓  The Last Ninja                     System 3                1987  │  │
│  │    ✓  Turrican                           Rainbow Arts            1990  │  │
│  │    …                                                                   │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │  ALREADY IMPORTED  (25)  [ show ]                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  42 of 67 selected                                                           │
└──────────────────────────────────────────────────────────────────────────────┘
```

With the ALREADY IMPORTED section expanded:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > Discover                         [Import <n> Games]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  GAME LIST                                                                   │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  NEW  (42)                                [Select All]  [Select None]  │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │       Title                              Publisher               Year  │  │
│  │  ────────────────────────────────────────────────────────────────────  │  │
│  │    ✓  Bubble Bobble                      Firebird                1987  │  │
│  │    ✓  The Last Ninja                     System 3                1987  │  │
│  │    …                                                                   │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │  ALREADY IMPORTED  (25)  [ hide ]         [Select All]  [Select None]  │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │       Title                              Publisher               Year  │  │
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

Shown when every discovered game is already in the library. All games are deselected by default.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > Discover                         [Import <n> Games]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  GAME LIST                                                                   │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  ALREADY IMPORTED  (67)                   [Select All]  [Select None]  │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │       Title                              Publisher               Year  │  │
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

Shown whenever at least one game was discovered (including the already-imported-only state). Disabled until discovery is complete and until at least one game is selected.

The label reflects the current selection count: `[Import 42 Games]`. When exactly one game is selected the label reads `[Import 1 Game]`. When no games are selected the label reads `[Import 0 Games]` and the CTA is disabled.

Begins the sequential per-game import flow, starting with the first selected game on the [Import Candidate screen](Import-Candidate-Screen). Games are processed in list order (NEW section first, then ALREADY IMPORTED). Deselected games are skipped entirely. When all selected games have been imported, returns to the [Import Games screen](Import-Games-Screen).

## GAME LIST

**Type:** Multi-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by title within each section<br/>
**Purpose:** Show all discovered games and allow the user to choose which to import<br/>

The list contains up to two sections, each shown only when its count is greater than zero:

- **NEW** — games whose ROMSet ID was not found in the library. Pre-selected by default.
- **ALREADY IMPORTED** — games whose ROMSet ID is already present in the library. Deselected by default. This section is collapsed by default when the NEW section is also present; it is shown expanded when it is the only section. Selecting `[ show ]` expands it; `[ hide ]` collapses it.

Each section header contains the section name, the game count, and — when the section is expanded — [Select All] and [Select None] controls scoped to that section. The controls are not shown when the section is collapsed.

Each row shows:

- A checkbox indicator: `✓` (selected) or `—` (deselected)
- Title — for recognised games, from the LoadC64 Catalogue; for unrecognised games, derived from the filename (see [Import Candidate screen](Import-Candidate-Screen))
- Publisher — from the LoadC64 Catalogue, or `—` if unrecognised
- Year — from the LoadC64 Catalogue, or `—` if unrecognised

Activating a row toggles its selection.

The list populates incrementally as discovery progresses. Games appear as their ROMSet ID is computed and matched against the library. The [Import N Games] CTA is disabled until discovery is complete.

The list scrolls vertically. There is no pagination.

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display the current selection count or a status message<br/>

When games are present:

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
- The ALREADY IMPORTED section is collapsed by default when the NEW section is present, and expanded by default when it is the only section.
- [Select All] and [Select None] in a section header are scoped to that section only.
- The selection count in the bottom bar and the [Import N Games] label update immediately when the user toggles a row or uses a section-level selection control.
- If an already-imported game is selected and imported, the existing library record is updated (upserted) rather than duplicated. The ROMSet ID is the stable key used to identify the existing record.
- The list populates incrementally during discovery. The [Import N Games] CTA is disabled until discovery is complete.
- Returning from a cancelled per-game import resumes from the next unprocessed selected game.
- When all selected games have been imported or skipped, returns to the [Import Games screen](Import-Games-Screen).
