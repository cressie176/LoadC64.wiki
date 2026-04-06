## Overview

Game import analyses one or more ROM files or directories and guides the user through creating game records, associating ROMs, and optionally fetching metadata and media from external catalogues.

Import is reached from the Admin Hub via Import Games.

---

## Input Types

Load!64 accepts the following inputs:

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

Before presenting candidates, Load!64 discovers the input and infers the most likely interpretation.

### ROM grouping heuristics

ROMs of the same type (e.g. `.d64`, `.tap`) within the same directory are compared by filename. If two or more filenames are the same length and differ by exactly one character, Load!64 treats them as multiple disks or tapes for the same game (e.g. `disk1.d64` / `disk2.d64`, `disc1.d64` / `disc2.d64`).

This heuristic is not applied to cartridges (`.crt`) since multiple cartridges for the same game are not a supported use case.

Where the heuristic would incorrectly group unrelated games (e.g. `turrican2.d64` / `turrican3.d64`), the user is given the option to skip the suggested grouping and import each game individually.

### ROMSet lookup

Before presenting candidates, Load!64 computes a ROMSet ID for each candidate group and looks it up in the Load!64 Catalogue. If a match is found, the known title, publisher, year, colour encoding, true drive emulation setting, and any associated catalogue IDs are included in the suggestion. The user may accept, override, or skip.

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

For each candidate game:

1. **Candidate** — Load!64 presents what is known about the game. For recognised games, title, publisher, year, and ROM count from the Load!64 Catalogue are shown. For unrecognised games, only the filename and ROM count are shown. The user confirms they want to import the game, or skips it. See [Import Candidate screen](Import-Candidate-Screen).

2. **Sources** — The user reviews existing catalogue sources and fetches metadata and media from one, or adds a new catalogue source. IDs pre-populated from the Load!64 Catalogue are shown. Fetching from a catalogue navigates through Game Info and Import Media before returning here. See [Game Catalogue Sources List screen](Game-Catalogue-Sources-List-Screen).

3. **Game info** — The user reviews and edits title, publisher, year, colour encoding, true drive emulation, and notes. If a fetch was performed, imported values are shown alongside current values for field-by-field acceptance. See [Game Info Edit screen](Game-Info-Edit-Screen).

4. **Media** — The user reviews cover, loading screen, title screen, and gameplay screen. If a fetch was performed, fetched images are available for each slot. See [Import Media screen](Import-Media-Screen).

5. **Controls** — The user reviews and configures players and controls. Player count is seeded from the `multiplayer_mode` supplied by the Load!64 Catalogue for recognised games; the user may add or remove players. See [Import Controls screen](Import-Controls-Screen).

6. **Profiles** — The user reviews the default profile inheritance setting and optionally assigns additional profiles to the game's launch configuration. See [Import Profiles screen](Import-Profiles-Screen).

7. **Compilations** — The user optionally assigns the game to one or more compilations, or creates a new compilation. See [Import Compilations screen](Import-Compilations-Screen).

8. **Summary** — The user reviews all choices before confirming. They may return to step 2 via [Manage Sources] to fetch from an additional source or manage existing ones, or confirm to create the game record. See [Import Summary screen](Import-Summary-Screen).


---

## Related

- [Audit](Audit)
- [ID Strategy](ID-Strategy)
- [Game ROM Edit screen](Game-ROM-Edit-Screen)
- [Import Candidate screen](Import-Candidate-Screen)
- [Game Info Edit screen](Game-Info-Edit-Screen)
- [Import Controls screen](Import-Controls-Screen)
- [Import Profiles screen](Import-Profiles-Screen)
- [Import Compilations screen](Import-Compilations-Screen)
- [Import Summary screen](Import-Summary-Screen)
