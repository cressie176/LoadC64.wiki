## 1. Overview
```
games/
└── <game-slug>--<id>/
    └── roms/
        ├── <rom-file-1>.d64
        └── <rom-file-2>.d64
```

**Required**: Yes<br/>
**Auto-generated**: No<br/>

ROM files for the game. Load!64 supports VICE-compatible formats including `.d64`, `.d71`, `.d81`, `.t64`, `.prg`, and `.crt`. There is no enforced naming convention for game ROM files. Files can be named according to user preference.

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

Games with multiple disks should store all ROM files in the roms/ directory. The load order is defined in the game's [launch.toml](Games#launch-configuration-file) file. Load!64 attaches only the first ROM at launch. Users can swap disks during gameplay via Load!64's UI using the [VICE TCP Monitor](VICE-TCP-Monitor#8-swap-disks-named-roms) detach/attach commands.

## 4. ROM Configuration

To specify ROM load order for multi-disk games, define the roms array in launch.toml.

### Parameters

| Name     | Type   | Required | Notes                                                          |
|----------|--------|----------|----------------------------------------------------------------|
| name     | string | yes      | Display label shown in Load!64 UI (e.g., "Disk A", "Side 1"). |
| filename | string | yes      | ROM filename in the roms/ directory.                           |

## 5. Example

```toml
[[roms]]
name = "Disk A"
filename = "disk-a.d64"

[[roms]]
name = "Disk B"
filename = "disk-b.d64"
```
