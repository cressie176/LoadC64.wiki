## Primary Purpose

Review discovered games, select which to import, and begin the per-game import flow.

## Main Screen Design

### Games found

Shown when at least one game was discovered. Games are grouped into two sections: **NEW** (not yet in the library) and **ALREADY IMPORTED** (ROMSet ID already present in the library). New games are pre-selected; already-imported games are deselected by default. The ALREADY IMPORTED section is collapsed by default.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > Discover    [Select All]  [Select None]  [Import <n> Games]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  GAME LIST                                                                   │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  NEW  (42)                                                             │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │    ✓  Bubble Bobble                                               New  │  │
│  │    ✓  Commando                                                    New  │  │
│  │    ✓  Defender                                                    New  │  │
│  │    ✓  Montezuma's Revenge                                         New  │  │
│  │    ✓  The Last Ninja                                              New  │  │
│  │    ✓  Turrican                                                    New  │  │
│  │    ✓  Wizball                                                     New  │  │
│  │    ✓  game-tape2                                                  New  │  │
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
│  Import Games > Discover    [Select All]  [Select None]  [Import <n> Games]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  GAME LIST                                                                   │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  NEW  (42)                                                             │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │    ✓  Bubble Bobble                                               New  │  │
│  │    ✓  Commando                                                    New  │  │
│  │    …                                                                   │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │  ALREADY IMPORTED  (25)  [ hide ]                                      │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │    —  International Soccer                                   Imported  │  │
│  │    —  Jet Set Willy                                          Imported  │  │
│  │    —  Paradroid                                              Imported  │  │
│  │    …                                                                   │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  42 of 67 selected                                                           │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Nothing to import

Shown when no games were discovered (e.g. the path contained no recognised ROM files).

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

[Import N Games] is not shown. Escape returns to the [Import Games screen](Import-Games-Screen) to select a different path.

## TOP BAR

**Focusable:** [Select All], [Select None], and [Import N Games] CTAs (games found); [Back] CTA only (nothing to import)<br/>
**Interactive:** [Select All], [Select None], and [Import N Games] CTAs (games found); [Back] CTA only (nothing to import)<br/>
**Purpose:** Identify the current screen and provide selection controls and the import action<br/>

### [Back] CTA

Only shown in the nothing-to-import state. Returns to the [Import Games screen](Import-Games-Screen).

### [Select All] CTA

Selects all games in both sections, including already-imported games.

### [Select None] CTA

Deselects all games in both sections.

### [Import N Games] CTA

Only shown when at least one game is selected. The label reflects the current selection count (e.g. `[Import 42 Games]`). When exactly one game is selected the label reads `[Import 1 Game]`.

Begins the sequential per-game import flow, starting with the first selected game on the [Import Candidate screen](Import-Candidate-Screen). Games are processed in list order (NEW section first, then ALREADY IMPORTED). Deselected games are skipped entirely. When all selected games have been imported, returns to the [Import Games screen](Import-Games-Screen).

## GAME LIST

**Type:** Multi-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by title within each section<br/>
**Purpose:** Show all discovered games and allow the user to choose which to import<br/>

The list is divided into two sections:

- **NEW** — games whose ROMSet ID was not found in the library. Pre-selected by default. The section count shows the total number of new games.
- **ALREADY IMPORTED** — games whose ROMSet ID is already present in the library. Deselected by default. The section count shows the total number of already-imported games. This section is collapsed by default; selecting the `[ show ]` toggle expands it, and `[ hide ]` collapses it again.

Each row shows:

- A checkbox indicator: `✓` (selected) or `—` (deselected)
- The game title — for recognised games, the title from the LoadC64 Catalogue; for unrecognised games, the title derived from the filename (see [Import Candidate screen](Import-Candidate-Screen) for the derivation rule)
- A status label: `New` or `Imported`, right-aligned

Activating a row toggles its selection.

The list populates incrementally as discovery progresses. Games appear as their ROMSet ID is computed and matched against the library. The [Import N Games] CTA is disabled until discovery is complete.

The list scrolls vertically. There is no pagination.

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display the current selection count and the nothing-to-import condition<br/>

While games are present, the bottom bar shows the selection count:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  42 of 67 selected                                                           │
└──────────────────────────────────────────────────────────────────────────────┘
```

When nothing was discovered:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Nothing to import.                                                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Behaviour

- New games are pre-selected on arrival; already-imported games are deselected.
- The ALREADY IMPORTED section is collapsed by default. The user expands it with `[ show ]` and collapses it with `[ hide ]`.
- The selection count in the bottom bar and the [Import N Games] label update immediately when the user toggles a row, uses [Select All], or uses [Select None].
- [Select All] includes already-imported games regardless of whether the section is expanded.
- [Select None] deselects everything regardless of section state.
- If an already-imported game is selected and imported, the existing library record is updated (upserted) rather than duplicated. The ROMSet ID is the stable key used to identify the existing record.
- The list populates incrementally during discovery. The [Import N Games] CTA is disabled and labelled `Scanning…` until discovery is complete.
- Returning from a cancelled per-game import resumes from the next unprocessed selected game.
- When all selected games have been imported or skipped, returns to the [Import Games screen](Import-Games-Screen).
