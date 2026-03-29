## Overview

Game import analyses one or more ROM files or directories and guides the user through creating game records, associating ROMs, and optionally fetching metadata and media from third-party sources.

Import is reached from the Admin Hub via Import Games.

---

## Input Types

Load!64 accepts the following inputs:

| Input | Notes |
|-------|-------|
| Single ROM file | One game, one disk/tape/cartridge |
| Multiple ROM files | May be multiple disks for one game, or multiple games |
| Single ZIP file | Expanded and treated as a directory |
| Directory of ROM files | May be one game (multi-disk) or multiple games |
| Directory of ZIP files | Treated as a collection of zipped games |
| Directory of game directories | Each subdirectory contains the ROMs for one game |
| General downloads directory | Mixed content — ROMs, ZIPs, and unrelated files |

---

## Analysis Phase

Before presenting suggestions, Load!64 analyses the input and infers the most likely interpretation.

### ROM grouping heuristics

ROMs of the same type (e.g. `.d64`, `.tap`) within the same directory are compared by filename. If two or more filenames are the same length and differ by exactly one character, Load!64 treats them as multiple disks or tapes for the same game (e.g. `disk1.d64` / `disk2.d64`, `disc1.d64` / `disc2.d64`).

This heuristic is not applied to cartridges (`.crt`) since multiple cartridges for the same game are not a supported use case.

Where the heuristic would incorrectly group unrelated games (e.g. `turrican2.d64` / `turrican3.d64`), the user is given the option to skip the suggested grouping and import each game individually.

### Online ROMSet lookup

Before presenting suggestions, Load!64 computes a ROMSet ID for each candidate group and queries the Load!64 online service to check whether the ROMSet is known. If a match is found, the known title, publisher, and year are included in the suggestion. The user may accept, override, or skip the metadata.

### Non-ROM files

Files that are not recognised ROM formats and not ZIP files are ignored. A summary of ignored files is shown to the user.

### Analysis outcomes

| Input pattern | Suggested treatment |
|---------------|---------------------|
| Single ROM file | Single game, single ROM |
| Multiple ROMs, similar filenames (one-char diff, same type) | Single game, multiple ROMs — prompt to confirm grouping |
| Multiple ROMs, dissimilar filenames | Multiple games — one per ROM |
| Single ZIP | Expand and re-analyse contents |
| Directory, single ROM | Single game, single ROM |
| Directory, similar ROMs | Single game, multiple ROMs — prompt to confirm grouping |
| Directory, dissimilar ROMs | Multiple games — one per ROM |
| Directory of ZIPs | Expand each ZIP and treat each as a separate game |
| Directory of game directories | One game per subdirectory |
| General downloads directory | Filter to ROMs and ZIPs, then apply directory rules |

---

## Import Flow

For each suggested game:

1. **Review suggestion** — Load!64 presents the proposed game title, publisher, year, and ROM list. If a ROMSet match was found online, the matched metadata is shown alongside the suggestion. The user may:
   - Accept the suggestion as-is
   - Edit any field before accepting
   - Skip this game entirely

2. **Metadata source** — If the user accepts or edits the suggestion, they may optionally link a third-party ID (MobyGames, Launchbox, GameBase64) to the game. Linking triggers a metadata fetch (see [Game Info Import](Game-Info-Import)).

3. **ROM labels** — ROM files are assigned default labels using the filename heuristic (see [Game ROM Edit screen](Game-ROM-Edit-Screen)). The user may edit labels before confirming.

4. **Confirmation** — The user confirms the import. Load!64 creates the game directory, copies the ROM files, creates the database record, and runs an audit.

---

## Confidence Tracking

Metadata acceptance and rejection are tracked by the Load!64 online service to build confidence scores for ROMSet-to-metadata associations:

- **Explicit acceptance** (user reviews and accepts) — tracked, increases confidence
- **Explicit rejection** (user reviews and rejects) — tracked, decreases confidence
- **Automatic acceptance** (user opts in to auto-import without review) — not tracked

Only metadata with a confidence score above a defined threshold is eligible for automatic acceptance. The threshold is defined by the Load!64 online service and may vary by data source.

---

## Related

- [Audit](Audit)
- [ID Strategy](ID-Strategy)
- [Game ROM Edit screen](Game-ROM-Edit-Screen)
- [Game Info Import](Game-Info-Import)
