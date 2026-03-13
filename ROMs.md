## 1. Overview

```
┌───────────────────────────────┐                 ┌────────────────────────────────────┐                ┌───────────────────────────────────────────┐
│                               │                 │                                    │               ╱│                                           │
│             Game              │┼───────────────┼│               ROMSet               │─────────────┼──│                    ROM                    │
│                               │                 │                                    │               ╲│                                           │
└───────────────────────────────┘                 ├────────────────────────────────────┤                ├───────────────────────────────────────────┤
                                                  │ id: integer [pk]                   │                │ id: integer [pk]                          │
                                                  │ game_id: integer [fk]              │                │ romset_id: integer [fk]                   │
                                                  │ signature: text [unique, required] │                │ label: text [unique(ROMSet)]              │
                                                  └────────────────────────────────────┘                │ order: integer [unique(ROMSet), required] │
                                                                                                        │ hash: text [unique(ROMSet), required]     │
                                                                                                        │ filename: text [unique(ROMSet), required] │
                                                                                                        └───────────────────────────────────────────┘
```

```
games/
└── <game-slug>--<id>/
    └── roms/
        ├── <rom-file-1>.d64
        └── <rom-file-2>.d64
```

ROM files are stored on disk under the game's `roms/` directory. Each game has exactly one ROMSet, which groups its ROM files and is identified by a unique signature. A ROMSet contains one or more ROMs, each referencing a file on disk by path. There is no enforced naming convention for ROM files.

## 2. Supported Formats

Load!64 supports VICE-compatible ROM formats including:
- `.d64` - Commodore 1541 disk image
- `.d71` - Commodore 1571 disk image
- `.d81` - Commodore 1581 disk image
- `.t64` - Tape archive format
- `.prg` - Program file
- `.crt` - Cartridge image

Refer to the VICE documentation for the complete list of supported formats.

## 3. Multi-Disk Games

Games with multiple disks should store all ROM files in the `roms/` directory. Load!64 attaches only the first ROM at launch. Users can swap disks during gameplay via Load!64's UI using the [VICE TCP Monitor](VICE-TCP-Monitor#8-swap-disks-named-roms) detach/attach commands.

## 4. Tables

### ROMSet

| Field     | Type    | PK  | FK      | Nullable | Unique | Description                        |
|-----------|---------|-----|---------|----------|--------|------------------------------------|
| id        | integer | yes |         |          |        | Surrogate primary key.             |
| game_id   | integer |     | Game.id |          |        | The game this ROMSet belongs to.   |
| signature | text    |     |         |          | yes    | Unique identifier for this ROMSet. |

### ROM

| Field     | Type    | PK  | FK        | Nullable | Unique         | Description                                                                                      |
|-----------|---------|-----|-----------|----------|----------------|--------------------------------------------------------------------------------------------------|
| id        | integer | yes |           |          |                | Surrogate primary key.                                                                           |
| romset_id | integer |     | ROMSet.id |          |                | The ROMSet this ROM belongs to.                                                                  |
| label     | text    |     |           | yes      | unique(ROMSet) | Human-readable label for the ROM (e.g. `"Disk 1"`).                                              |
| order     | integer |     |           |          | unique(ROMSet) | Attach order within the ROMSet.                                                                  |
| hash      | text    |     |           |          | unique(ROMSet) | Content hash of the ROM file.                                                                    |
| filename  | text    |     |           |          | unique(ROMSet) | Filename of the ROM (e.g. `"wizball.d64"`). Resolved to `<game_dir>/roms/<filename>` at runtime. |

## 5. Example

**romset**

| id | game_id | signature    |
|----|---------|--------------|
| 1  | 1       | a1b2c3d4e5f6 |
| 2  | 2       | b2c3d4e5f6a1 |

**rom**

| id | romset_id | label  | order | hash         | filename                |
|----|-----------|--------|-------|--------------|-------------------------|
| 1  | 1         | Disk 1 | 1     | 9f8e7d6c5b4a | atic-atac-disk1.d64     |
| 2  | 1         | Disk 2 | 2     | 4a5b6c7d8e9f | atic-atac-disk2.d64     |
| 3  | 2         |        | 1     | 1a2b3c4d5e6f | wizball.d64             |
