## 1. Overview
```
┌─────────────────────────────┐                                                                                   ┌───────────────────────────────┐
│                             │╲                                                                                 ╱│                               │
│           Machine           │──┼────────────────────┐                                   ┌─────────────────────○─│        ThirdPartyGame         │
│                             │╱                      │                                   │                      ╲│                               │
└─────────────────────────────┘                       │                                   │                       └───────────────────────────────┘
                                                      ○                                   │
                                                     ╱│╲                                  ┼
┌─────────────────────────────┐                ┌─────────────────────────────────────────────────┐               ┌───────────────────────────────┐
│                             │╲               │                                                 │╲             ╱│                               │
│         GameControl         │─○─────────────┼│                      Game                       │─○───────────○─│           GameList            │
│                             │╱               │                                                 │╱             ╲│                               │
└─────────────────────────────┘                ├─────────────────────────────────────────────────┤               └───────────────────────────────┘
                                               │ id: integer [pk]                                │
┌─────────────────────────────┐                │ title: text [required]                          │               ┌───────────────────────────────┐
│                             │╲               │ sort_title: text [required]                     │               │                               │
│           Player            │─○──────────────│ year: integer                                   │┼─────────────┼│            ROMSet             │
│                             │╱               │ publisher: text                                 │               │                               │
└─────────────────────────────┘                │ multiplayer_mode: multimplayer_modes [required] │               └───────────────────────────────┘
                                               │ notes: text                                     │
                                               │ colour_encoding: colour_encodings [required]    │
                                               │ true_drive_emulation: boolean [required]        │                                               
                                               └─────────────────────────────────────────────────┘               ┌───────────────────────────────┐
                                                       ┼                                 │                      ╱│                               │
                                                       │                                 └─────────────────────○─│             Media             │
                                                       │                                                        ╲│                               │
                                                       ┼                                                         └───────────────────────────────┘
                                           ┌───────────────────────┐
                                           │                       │
                                           │  LaunchConfiguration  │
                                           │                       │
                                           └───────────────────────┘
```

```
games/
└── <slug>/
    ├── disks/
    ├── media/
    ├── roms/
    └── snapshots/
```

A game represents a single C64 title in the library. Each game has exactly one [ROMSet](ROMs), one [LaunchConfiguration](Launch-Configuration), and belongs to zero or more [Lists](Lists). Games may also be associated with a [ThirdPartyGame](Third-Party-Games) record linking to external metadata sources.

Every game is added to the `"Untested Games"` list on import. The user removes it from that list once they have verified the game works correctly.

ROM files, media, snapshots, and additional disk images are stored on disk under the game's directory. The directory name is the game's slug (e.g. `last-ninja-the--b4e8f1c2`). See [ID Strategy](../ID-Strategy) for details on folder naming and re-association.

The `disks/` directory is the default location for additional disk images, including blank disks created outside of Load!64. It is not created automatically — Load!64 creates it on first use when the user selects "Other disk…" and saves a file there.

## 2. Sort Title Derivation

`sort_title` is derived from `title` and `year` at import and can be regenerated by the user at any time. The derivation rules are:

1. If the title begins with a leading article (`The`, `A`, `An`), move it to the end preceded by a comma (e.g. `"The Last Ninja"` → `"Last Ninja, The"`).
2. If `year` is set, append it in parentheses (e.g. `"Last Ninja, The (1987)"`).

The year suffix disambiguates games that share a title. If two games have the same derived title and neither has a year, they fall back to ordering by internal game id.

| title               | year | sort_title                    |
|---------------------|------|-------------------------------|
| The Last Ninja      | 1987 | Last Ninja, The (1987)        |
| Atic Atac           | 1983 | Atic Atac (1983)              |
| Jet                 | 1983 | Jet (1983)                    |
| Jet                 | 1984 | Jet (1984)                    |
| Kung-Fu Master      |      | Kung-Fu Master                |

## 3. Slugs

The slug is derived from `sort_title` and the first 8 characters of the ROMSet's rsid. The `sort_title` portion is produced by applying the following rules to the sort title:

- Lowercase ASCII letters (a-z)
- Digits (0-9)
- Hyphens (-) as word separators
- Must not begin or end with a hyphen
- Must not contain consecutive hyphens

The two parts are joined with `--` to form the slug:

| sort_title                 | rsid (first 8) | slug                                   |
|----------------------------|----------------|----------------------------------------|
| Atic Atac (1983)           | `a3f9c2d1`     | `atic-atac-1983--a3f9c2d1`             |
| Last Ninja, The (1987)     | `b4e8f1c2`     | `last-ninja-the-1987--b4e8f1c2`        |
| Kung-Fu Master             | `c5d7e0b3`     | `kung-fu-master--c5d7e0b3`             |
| Boulder Dash II (1985)     | `d6c6f9a4`     | `boulder-dash-ii-1985--d6c6f9a4`       |
| Q*bert (1983)              | `e7b5g8h5`     | `qbert-1983--e7b5g8h5`                 |

The short rsid ensures uniqueness even when two games produce the same title-derived portion. The slug is initialised at import and does not change if `sort_title` is later edited.

## 3. Tables

### Game

| Field                | Type              | PK  | FK | Nullable | Unique | Description                                                                                                  |
|----------------------|-------------------|-----|----|----------|--------|--------------------------------------------------------------------------------------------------------------|
| id                   | integer           | yes |    |          |        | Surrogate primary key.                                                                                       |
| title                | text              |     |    |          |        | Human-readable display title (e.g. `"The Last Ninja"`).                                                      |
| sort_title           | text              |     |    |          |        | Title used for sorting (e.g. `"Last Ninja, The (1987)"`). Derived from title and year; editable by the user. |
| slug                 | text              |     |    |          | yes    | Unique identifier and folder name (e.g. `last-ninja-the-1987--b4e8f1c2`). Initialised at import.             |
| year                 | integer           |     |    | yes      |        | Year of original publication.                                                                                |
| publisher            | text              |     |    | yes      |        | Name of the original publisher.                                                                              |
| multiplayer_mode     | multiplayer_modes |     |    |          |        | Whether the game supports multiplayer, and if so, whether players take turns or play simultaneously.         |
| colour_encoding      | colour_encodings  |     |    |          |        | The TV colour encoding standard(s) the game supports.                                                        |
| true_drive_emulation | boolean           |     |    |          |        | Whether the game requires true drive emulation in VICE.                                                      |
| notes                | text              |     |    | yes      |        | Free-text notes about the game.                                                                              |

### multiplayer_modes

| Value          | Description                                                              |
|----------------|--------------------------------------------------------------------------|
| `not_applicable` | No players (e.g. a demo). No player records are created at import.     |
| `single`         | One player only.                                                       |
| `sequential`     | Multiple players taking turns on a single input device.                |
| `simultaneous`   | Multiple players active at the same time, each with their own input.   |
| `unknown`        | Player mode not known.                                                 |

### colour_encodings

| Value        | Description                                              |
|--------------|----------------------------------------------------------|
| `pal`        | PAL only.                                                |
| `ntsc`       | NTSC only.                                               |
| `pal_ntsc`   | Confirmed to support both PAL and NTSC.                  |
| `pal_ntsc_q` | Likely supports both PAL and NTSC, but not confirmed.    |
| `unknown`    | Colour encoding not known.                               |

## 4. Import Defaults

`multiplayer_mode` and the catalogue's `control_method` together determine how many [Player](Player-Controls) records are created at import. The player count and control method are not stored on the Game entity — they are derived from the Player records and their port assignments.

| multiplayer_mode  | control_method         | Players created |
|-------------------|------------------------|-----------------|
| `not_applicable`  | any                    | 0               |
| `unknown`         | any                    | 1               |
| `single`          | joystick               | 1               |
| `sequential`      | joystick               | 1               |
| `simultaneous`    | joystick               | 2               |
| any               | keyboard               | 0               |
| any               | other                  | 0               |

Joystick players are created with the default game controls (up, down, left, right, fire, space) and default port assignments. Keyboard and other control methods are unsupported for automatic player setup — the user may add players manually if needed.

## 5. Example

**game**

| id | title          | sort_title             | slug                          | year | publisher | multiplayer_mode | colour_encoding | true_drive_emulation | notes |
|----|----------------|------------------------|-------------------------------|------|-----------|------------------|-----------------|----------------------|-------|
| 1  | The Last Ninja | Last Ninja, The (1987) | last-ninja-the-1987--b4e8f1c2 | 1987 | System 3  | sequential       | pal             | false                |       |
