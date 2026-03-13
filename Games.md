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
└── <game-slug>--<id>/
    ├── media/
    ├── roms/
    └── snapshots/
```

A game represents a single C64 title in the library. Each game has exactly one [ROMSet](ROMs), one [LaunchConfiguration](Launch-Configuration), and belongs to zero or more [Lists](Lists). Games may also be associated with a [ThirdPartyGame](Third-Party-Games) record linking to external metadata sources.

ROM files, media, and snapshots are stored on disk under the game's directory. The directory name combines a slug derived from `sort_title` with the game's `id` (e.g. `atic-atac--1`).

## 2. Slugs

The slug is derived from `sort_title` by applying the following rules:

- Lowercase ASCII letters (a-z)
- Digits (0-9)
- Hyphens (-) as word separators
- Must not begin or end with a hyphen
- Must not contain consecutive hyphens

| sort_title        | slug              |
|-------------------|-------------------|
| Atic Atac         | `atic-atac`       |
| Last Ninja, The   | `last-ninja-the`  |
| Kung-Fu Master    | `kung-fu-master`  |
| Boulder Dash II   | `boulder-dash-ii` |
| Q*bert            | `qbert`           |

The slug is combined with the game's `id` to form the directory name (e.g. `atic-atac--1`, `last-ninja-the--4`). This ensures uniqueness even when two games produce the same slug.

## 2. Tables

### Game

| Field      | Type    | PK  | FK  | Nullable | Unique | Description                                              |
|------------|---------|-----|-----|----------|--------|----------------------------------------------------------|
| id         | integer | yes |     |          |        | Surrogate primary key.                                   |
| title      | text    |     |     |          |        | Human-readable display title (e.g. `"The Last Ninja"`).  |
| sort_title | text    |     |     |          |        | Title used for sorting (e.g. `"Last Ninja, The"`).       |
| year       | integer |     |     | yes      |        | Year of original publication.                            |
| publisher  | text    |     |     | yes      |        | Name of the original publisher.                          |
| notes      | text    |     |     | yes      |        | Free-text notes about the game.                          |

## 3. Example

**game**

| id | title           | sort_title      | year | publisher              | notes |
|----|-----------------|-----------------|------|------------------------|-------|
| 1  | Atic Atac       | Atic Atac       | 1983 | Ultimate Play the Game |       |
| 2  | Wizball         | Wizball         | 1987 | Ocean                  |       |
| 3  | Boulder Dash II | Boulder Dash II | 1985 | First Star Software    |       |
| 4  | The Last Ninja  | Last Ninja, The | 1987 | System 3               |       |
