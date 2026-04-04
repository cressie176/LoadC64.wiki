## Primary Purpose

Confirm whether to import the current game or skip it.

This is the first per-game step in the import flow. What is shown depends on whether the ROMSet was recognised by the Load!64 Catalogue.

## Main Screen Design

### Recognised game

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import – Suggestion                              [Import]  [Skip]  [Abort]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  SUMMARY                                                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  Title      The Last Ninja                                             │  │
│  │  Publisher  System 3                                                   │  │
│  │  Year       1987                                                       │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  ROMS                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  last-ninja-1.d64                                                      │  │
│  │  last-ninja-2.d64                                                      │  │
│  │  last-ninja-3.d64                                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Unrecognised game

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import – Suggestion                              [Import]  [Skip]  [Abort]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ROMS                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  turrican2.d64                                                         │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Not in Load!64 Catalogue — you can add details on the next screens.         │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Skip], [Import], and [Abort] CTAs<br/>
**Interactive:** [Skip], [Import], and [Abort] CTAs<br/>
**Purpose:** Identify the current step and provide the import, skip, and abort actions<br/>

### [Import] CTA

Confirms intent to import this game. Navigates to the [Import External ID screen](Import-External-ID-Screen).

### [Skip] CTA

Does not import this game. Advances to the next suggestion in the queue. No record is created.

### [Abort] CTA

Opens a confirmation overlay before abandoning the import session.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Abort import?                │                          │
│                    │                              │                          │
│                    │ Remaining games will not be  │                          │
│                    │ imported.                    │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                              |
|--------|------------------------------------------------------------------------|
| Yes    | Abandon the import session and return to the [Import Games screen](Import-Games-Screen) |
| No     | Close the overlay and return to the Suggestion screen                  |

## SUMMARY

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Show what is known about the game so the user can make an informed decision<br/>

Shown for recognised games only. Displays Title, Publisher, and Year from the Load!64 Catalogue. Not shown for unrecognised games — the ROMS list is the only available information.

## ROMS

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Show the ROM files that will be imported, in the order they will be assigned<br/>

Lists each ROM filename in import order. For multi-disk or multi-tape games, the order determines disk/tape numbering. Shown for both recognised and unrecognised games.

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Surface the unrecognised notice where applicable<br/>

For unrecognised games:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Not in Load!64 Catalogue — you can add details on the next screens.         │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Behaviour

- When all games in the queue have been imported or skipped, returns to the [Import Games screen](Import-Games-Screen).
