## Primary Purpose

Review the discovery summary and begin the per-game import flow.

## Main Screen Design

### Games found

Shown when at least one game is ready to import. A fixed sample of up to five suggestions is shown; the full import queue is processed sequentially once the user starts.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > Discover                                     [Next]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  SUMMARY                                                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  Games          312                                                    │  │
│  │  Recognised     285                                                    │  │
│  │  Unrecognised    27                                                    │  │
│  │  Duplicates      14                                                    │  │
│  │  Unsuported      53                                                    │  │
│  │                                                                        │  │
│  │  Sample                                                                │  │
│  │  ┌──────────────────────────────────────────────────────────────────┐  │  │
│  │  │   Title                  Publisher        Year   ROMs            │  │  │
│  │  ├──────────────────────────────────────────────────────────────────┤  │  │
│  │  │   The Last Ninja         System 3         1987   3               │  │  │
│  │  │   Turrican               Rainbow Arts     1990   1               │  │  │
│  │  │   Wizball                Ocean            1987   1               │  │  │
│  │  │   game-tape2             —                —      2               │  │  │
│  │  │   turrican2              —                —      1               │  │  │
│  │  └──────────────────────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Nothing to import

Shown when no games are queued for import (all were duplicates, unsupported, or the path contained no ROM files).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > Discover                                             [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  SUMMARY                                                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  Games            0                                                    │  │
│  │  Recognised       0                                                    │  │
│  │  Unrecognised     0                                                    │  │
│  │  Duplicates      14                                                    │  │
│  │  Unsuported      53                                                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Nothing to import.                                                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

[Next] is not shown. Escape returns to the [Import Games screen](Import-Games-Screen) to select a different path.

## TOP BAR

**Focusable:** [Next] and [Back] CTAs (games found); [Back] CTA only (nothing to import)<br/>
**Interactive:** [Next] and [Back] CTAs (games found); [Back] CTA only (nothing to import)<br/>
**Purpose:** Identify the current screen and, when games are ready, start the per-game import flow<br/>

### [Back] CTA

Returns to the previous screen.

### [Next] CTA

Only shown when the Games count is greater than zero. Begins the sequential per-game import flow, starting with the first suggestion on the [Import Candidate screen](Import-Candidate-Screen). Each game is processed in turn; when all games have been imported or skipped, returns to the [Import Games screen](Import-Games-Screen).

## SUMMARY

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Show discovery results before committing to import<br/>

The summary always shows:

- **Games** — number of games that will be processed (excludes duplicates)
- **Recognised** — number of games whose ROMSet was found in the Load!64 Catalogue
- **Unrecognised** — number of games whose ROMSet was not found; only the filename is available until the user links an third party catalogue
- **Duplicates** — number of games whose ROMSet already exists in the library; these are excluded from the import queue
- **Ignored** — number of files that were not recognised ROM formats and were not processed

The **Sample** section is shown only when Games is greater than zero. It shows up to five entries from the import queue, in the order they will be processed. Each row shows the title (from the Load!64 Catalogue), publisher, year, and ROM count for recognised games. 

Unrecognised games derive the `<Title>` from the filename , and `—` for publisher and year. See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

The sample is for orientation only; the full queue is worked through during the per-game flow.

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display the nothing-to-import condition<br/>

When nothing is queued for import:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Nothing to import.                                                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Behaviour

- Running discovery on the same path a second time re-runs from scratch. Games imported in a prior session appear as duplicates.
- Returning from a cancelled per-game import resumes from the next unprocessed suggestion.
- When all suggestions have been imported or skipped, returns to the [Import Games screen](Import-Games-Screen).
