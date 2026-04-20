## Overview

Game import analyses one or more ROM files or directories and guides the user through creating game records, associating ROMs, and optionally fetching metadata and media from external catalogues.

Import is reached from the Admin Hub via Import Games.

---

## Input Types

LoadC64 accepts the following inputs:

| Input                         | Notes                                                 |
|-------------------------------|-------------------------------------------------------|
| Single ROM file               | One game, one disk/tape/cartridge                     |
| Multiple ROM files            | May be multiple disks for one game, or multiple games |
| Single ZIP file               | Expanded and treated as a directory                   |
| Directory of ROM files        | May be one game (multi-disk) or multiple games        |
| Directory of ZIP files        | Treated as a collection of zipped games               |
| Directory of game directories | Each subdirectory contains the ROMs for one game      |
| General downloads directory   | Mixed content — ROMs, ZIPs, and unrelated files       |

## Discovery Phase

Before presenting candidates, LoadC64 discovers the input and infers the most likely interpretation.

### ROM grouping heuristics

ROMs of the same type (e.g. `.d64`, `.tap`) within the same directory are compared by filename. If two or more filenames are the same length and differ by exactly one character, LoadC64 treats them as multiple disks or tapes for the same game (e.g. `disk1.d64` / `disk2.d64`, `disc1.d64` / `disc2.d64`).

This heuristic is not applied to cartridges (`.crt`) since multiple cartridges for the same game are not a supported use case.

Where the heuristic would incorrectly group unrelated games (e.g. `turrican2.d64` / `turrican3.d64`), the user is given the option to skip the suggested grouping and import each game individually.

### ROMSet lookup

Before presenting candidates, LoadC64 computes a ROMSet ID for each candidate group. This involves hashing each ROM file; progress is shown in the bottom bar of the [Import Games screen](Import-Games-Screen) as `Scanning ROMs… <n> of <total>`, updating incrementally as each ROM is hashed.

Once the ROMSet ID is computed, LoadC64 checks the LoadC64 Catalogue for a known match and also checks the library to determine whether the game has already been imported. If a catalogue match is found, the known title, publisher, year, colour encoding, true drive emulation setting, and any associated catalogue IDs are included in the suggestion. The user may accept, override, or skip.

Games are classified as:

- **New** — ROMSet ID not found in the library
- **Already imported** — ROMSet ID already present in the library

The [Import Discovery screen](Import-Discovery-Screen) shows all discovered games in two sections. New games are pre-selected; already-imported games are deselected by default. If the user selects and re-imports an already-imported game, the existing library record is updated (upserted) using the ROMSet ID as the stable key. No duplicate record is created.

### Non-ROM files

Files that are not recognised ROM formats and not ZIP files are ignored. A summary of ignored files is shown to the user.

### Discovery outcomes

| Input pattern                                               | Suggested treatment                                     |
|-------------------------------------------------------------|---------------------------------------------------------|
| Single ROM file                                             | Single game, single ROM                                 |
| Multiple ROMs, similar filenames (one-char diff, same type) | Single game, multiple ROMs — prompt to confirm grouping |
| Multiple ROMs, dissimilar filenames                         | Multiple games — one per ROM                            |
| Single ZIP                                                  | Expand and re-discover contents                         |
| Directory, single ROM                                       | Single game, single ROM                                 |
| Directory, similar ROMs                                     | Single game, multiple ROMs — prompt to confirm grouping |
| Directory, dissimilar ROMs                                  | Multiple games — one per ROM                            |
| Directory of ZIPs                                           | Expand each ZIP and treat each as a separate game       |
| Directory of game directories                               | One game per subdirectory                               |
| General downloads directory                                 | Filter to ROMs and ZIPs, then apply directory rules     |

---

## Import Flow

Before the per-game flow begins, the user reviews all discovered games on the [Import Discovery screen](Import-Discovery-Screen) and selects which to import. New games are pre-selected; already-imported games are deselected by default. The user may adjust the selection before proceeding.

For each selected game:

1. **Candidate** — LoadC64 presents what is known about the game. For recognised games, title, publisher, year, and ROM count from the LoadC64 Catalogue are shown. For unrecognised games, only the filename and ROM count are shown. The user confirms they want to import the game, or skips it. See [Import Candidate screen](Import-Candidate-Screen).

2. **Details** — The user reviews and edits title, publisher, year, colour encoding, true drive emulation, and notes. A [Get Details] button navigates to the [Get from Catalogue screen](Catalogue-Get-Entry-Screen), where the user selects a catalogue, confirms or edits the ID, and triggers a fetch. Fetched values are shown alongside current values for field-by-field acceptance. Fetching is optional — the user may skip it and proceed directly. See [Game Details Edit screen](Game-Details-Edit-Screen).

3. **Media** — The user assigns cover art and screenshots. [Get Media] navigates to a source selector (From catalogue, From URL, or From file), and returned images are added to the candidates grid for selection. See [Cover Art screen](Media-Cover-Art-Selection-Screen) and [Screenshots screen](Media-Screenshots-Selection-Screen).

4. **Controls** — The user reviews and configures players and controls. Player count is seeded from the `multiplayer_mode` supplied by the LoadC64 Catalogue for recognised games; the user may add or remove players. See [Import Controls screen](Import-Controls-Screen).

5. **Profiles** — The user reviews the default profile inheritance setting and optionally assigns additional profiles to the game's launch configuration. See [Import Profiles screen](Import-Profiles-Screen).

6. **Compilations** — The user optionally assigns the game to one or more compilations, or creates a new compilation. See [Import Compilations screen](Import-Compilations-Screen).

7. **Summary** — The user reviews all choices before confirming, then confirms to create the game record. See [Import Summary screen](Import-Summary-Screen).


---

## Related

- [Audit](Audit)
- [ID Strategy](ID-Strategy)
- [ROM Add screen](ROM-Add-Screen)
- [ROM Edit screen](ROM-Edit-Screen)
- [Import Candidate screen](Import-Candidate-Screen)
- [Game Details Edit screen](Game-Details-Edit-Screen)
- [Get from Catalogue screen](Catalogue-Get-Entry-Screen)
- [Cover Art screen](Media-Cover-Art-Selection-Screen)
- [Screenshots screen](Media-Screenshots-Selection-Screen)
- [Import Controls screen](Import-Controls-Screen)
- [Import Profiles screen](Import-Profiles-Screen)
- [Import Compilations screen](Import-Compilations-Screen)
- [Import Summary screen](Import-Summary-Screen)
