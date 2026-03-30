## 1. Overview
```
┌─────────────────────────────┐                                                                 ┌───────────────────────────────┐
│                             │╲                                                               ╱│                               │
│           Machine           │──┼────────────────────┐                 ┌─────────────────────○─│        ThirdPartyGame         │
│                             │╱                      │                 │                      ╲│                               │
└─────────────────────────────┘                       │                 │                       └───────────────────────────────┘
                                                      ○                 │
                                                     ╱│╲                ┼
┌─────────────────────────────┐                ┌───────────────────────────────┐                ┌───────────────────────────────┐
│                             │╲               │                               │╲              ╱│                               │
│         GameControl         │─○─────────────┼│             Game              │─○────────────○─│           GameList            │
│                             │╱               │                               │╱              ╲│                               │
└─────────────────────────────┘                ├───────────────────────────────┤                └───────────────────────────────┘
                                               │ id: integer [pk]              │
┌─────────────────────────────┐                │ title: text [required]        │                ┌───────────────────────────────┐
│                             │╲               │ sort_title: text [required]   │                │                               │
│           Player            │─○──────────────│ year: integer                 │┼──────────────┼│            ROMSet             │
│                             │╱               │ publisher: text               │                │                               │
└─────────────────────────────┘                │ notes: text                   │                └───────────────────────────────┘
                                               └───────────────────────────────┘
                                                               ┼
                                                               │
                                                               │
                                                               ┼
                                                   ┌───────────────────────┐
                                                   │                       │
                                                   │  LaunchConfiguration  │
                                                   │                       │
                                                   └───────────────────────┘
```

```
games/
└── <slug>/
    ├── media/
    ├── roms/
    └── snapshots/
```

A game represents a single C64 title in the library. Each game has exactly one [ROMSet](ROMs), one [LaunchConfiguration](Launch-Configuration), and belongs to zero or more [Lists](Lists). Games may also be associated with a [ThirdPartyGame](Third-Party-Games) record linking to external metadata sources.

Every game is added to the `"Untested Games"` list on import. The user removes it from that list once they have verified the game works correctly.

ROM files, media, and snapshots are stored on disk under the game's directory. The directory name is the game's slug (e.g. `last-ninja-the--b4e8f1c2`). See [ID Strategy](../ID-Strategy) for details on folder naming and re-association.

## 2. Slugs

The slug is derived from `sort_title` and the first 8 characters of the ROMSet's rsid. The `sort_title` portion is produced by applying the following rules:

- Lowercase ASCII letters (a-z)
- Digits (0-9)
- Hyphens (-) as word separators
- Must not begin or end with a hyphen
- Must not contain consecutive hyphens

The two parts are joined with `--` to form the slug:

| sort_title      | rsid (first 8) | slug                         |
|-----------------|----------------|------------------------------|
| Atic Atac       | `a3f9c2d1`     | `atic-atac--a3f9c2d1`        |
| Last Ninja, The | `b4e8f1c2`     | `last-ninja-the--b4e8f1c2`   |
| Kung-Fu Master  | `c5d7e0b3`     | `kung-fu-master--c5d7e0b3`   |
| Boulder Dash II | `d6c6f9a4`     | `boulder-dash-ii--d6c6f9a4`  |
| Q*bert          | `e7b5g8h5`     | `qbert--e7b5g8h5`            |

The short rsid ensures uniqueness even when two games produce the same title-derived portion. The slug is initialised at import and does not change if `sort_title` is later edited.

## 3. Tables

### Game

| Field      | Type    | PK  | FK | Nullable | Unique | Description                                                                                 |
|------------|---------|-----|----|----------|--------|---------------------------------------------------------------------------------------------|
| id         | integer | yes |    |          |        | Surrogate primary key.                                                                      |
| title      | text    |     |    |          |        | Human-readable display title (e.g. `"The Last Ninja"`).                                     |
| sort_title | text    |     |    |          |        | Title used for sorting (e.g. `"Last Ninja, The"`).                                          |
| slug       | text    |     |    |          | yes    | Unique identifier and folder name (e.g. `last-ninja-the--b4e8f1c2`). Initialised at import. |
| year       | integer |     |    | yes      |        | Year of original publication.                                                               |
| publisher  | text    |     |    | yes      |        | Name of the original publisher.                                                             |
| notes      | text    |     |    | yes      |        | Free-text notes about the game.                                                             |

## 4. Example

**game**

| id | title          | sort_title      | slug                     | year | publisher | notes |
|----|----------------|-----------------|--------------------------|------|-----------|-------|
| 1  | The Last Ninja | Last Ninja, The | last-ninja-the--b4e8f1c2 | 1987 | System 3  |       |
