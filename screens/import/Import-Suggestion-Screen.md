## Primary Purpose

Confirm whether to import the current game or skip it.

This is the first per-game step in the import flow. What is shown depends on whether the ROMSet was recognised by the Load!64 Catalogue.

## Main Screen Design

### Recognised game

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title>                             [Next]  [Skip]  [Abort]  │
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
│  │ Label          Filename                                                │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │ Disk 1         last-ninja-the-disk1.d64                                │  │
│  │ Disk 2         last-ninja-the-disk2.d64                                │  │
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
│  Import Games > <Title>                             [Next]  [Skip]  [Abort]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ROMS                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ Label          Filename                                                │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │ Disk 1         turrican2-1.d64                                         │  │
│  │ Disk 2         turrican2-2.d64                                         │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Not found in the Load!64 Catalogue — Add details on the next screens.       │
└──────────────────────────────────────────────────────────────────────────────┘
```

ROM Labels are assigned in the filenames alphabetical order based on the file type (.d64 extention is a Disk, t64 for Tape etc).

## TOP BAR

**Focusable:** [Skip], [Next], and [Abort] CTAs<br/>
**Interactive:** [Skip], [Next], and [Abort] CTAs<br/>
**Purpose:** Show the game being imported and provide the import, skip, and abort actions<br/>

The title displays `Import Games > <Title>` where `<Title>` is:

- **Recognised games** — the game title from the Load!64 Catalogue
- **Unrecognised, single ROM** — the ROM filename without extension
- **Unrecognised, multiple ROMs** — the common filename prefix without extension (e.g. `last-ninja-1.d64` / `last-ninja-2.d64` → `last-ninja`)

### [Next] CTA

Confirms intent to import this game. Navigates to the [Game Catalogue Sources List screen](Game-Catalogue-Sources-List-Screen) in import mode.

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
│  Not found in thi Load!64 Catalogue — Add details on the next screens.       │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Behaviour

- When all games in the queue have been imported or skipped, returns to the [Import Games screen](Import-Games-Screen).
