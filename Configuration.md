## 1. Data Directory Structure

The Load!64 data directory contains the following structure:

```
Load64/
├── load64.toml
├── cache/
├── controllers/
├── controller-families/
├── games/
├── profiles/
└── state/
```

## 2. Initialisation

On application startup, Load!64 performs the following steps:

1. **Data directory validation**: Validates the data directory structure. If the structure is missing or invalid, creates or repairs it.
2. **Configuration validation**: Validates the load64.toml file. If the file is missing or invalid, prompts the user for any missing configuration and persists it to load64.toml.
3. **Game library indexing**: Indexes the game library by scanning the games directory.
4. **Cache loading**: Loads the game library data from the cache. If the cache is stale, missing, or invalid, audits the game library and rebuilds the cache.

During the audit process, Load!64 validates:
- Configuration file syntax and required fields
- Media file dimensions (must match specified requirements)
- ROM file existence and readability
- Snapshot file validity

If validation failures occur, Load!64 will warn the user and prevent the cache from loading until issues are resolved.

## 3. Load!64 Configuration File

**Purpose**: Defines the user configurable application and emulator settings required to run Load!64.<br/>
**Location**: `<data-dir>/load64.toml`<br/>
**Required**: Yes<br/>

#### Parameters

| Name             | Type   | Required | Notes                                                                 |
|------------------|--------|----------|-----------------------------------------------------------------------|
| vice_x64sc_path  | string | yes      | Absolute path to the VICE x64sc binary.                               |
| log_level        | string | no       | One of: `trace`, `debug`, `info`, `warn`, `error`.                    |
| log_file         | string | no       | An absolute or relative file path for capturing log output.           |

#### Example

```toml
# VICE binaries
vice_x64sc_path = "/Applications/VICE/bin/x64sc"

# Logging
log_level = "debug"
log_file  = "load64.log"
```

## 4. Cache

```
cache/
├── library.data
└── library-index.toml
```

### 4.1 Library Data File

**Purpose**: Stores the serialised, derived in memory library model used at runtime for fast startup and querying.<br/>
**Location**: `<data-dir>/cache/library.data`<br/>
**Required**: Yes<br/>

### 4.2 Library Index File

**Purpose**: Contains the deterministic fingerprint of library input files used to determine whether the cached library remains valid.<br/>
**Location**: `<data-dir>/cache/library-index.toml`<br/>
**Required**: Yes<br/>

The cache index is generated using the following process:

1. Enumerate the following files:

    - `load64.toml`
    - `controllers/*.toml`
    - `controller-families/*.toml`
    - `games/*/game.toml`
    - `games/*/launch.toml`
    - `games/*/library.toml`
    - `games/*/roms/*`
    - `games/*/media/*`

2. Record each file's path, size, and mtime.
3. Sort the file records by `path` in ascending lexicographic order.
4. Build canonical string in the format `<path>\0<size>\0<mtime>\n`.
5. Compute a blake3 hash of the resulting byte sequence.
6. Convert the hash to a lowercase hexadecimal string.
7. Persist the algorithm version, hash algorithm used, and digest.

#### Parameters

| Name            | Type   | Required | Notes                                                                 |
|-----------------|--------|----------|-----------------------------------------------------------------------|
| version         | integer| yes      | Cache index schema version. Increment if the algorithm changes.       |
| hash_algorithm  | string | yes      | Hash algorithm used to compute the digest, e.g. `blake3`.             |
| digest          | string | yes      | Lowercase hexadecimal hash of the canonical input byte sequence.      |

#### Example

```toml
version = 1
hash_algorithm = "blake3"
digest = "6d3a2f0f0d7f2e0f9c1a9f6f6f2b5c3b0d9e4a0a2f4b1c8e3a9d2b1c0e7f1234"
```

## 5. State

```
state/
└── state.toml
```

### 5.1 State File

**Purpose**: Contains application state.<br/>
**Location**: `<data-dir>/state/state.toml`<br/>
**Required**: Yes<br/>

#### Parameters

| Name                  | Type     | Required | Notes                                                                 |
|-----------------------|----------|----------|-----------------------------------------------------------------------|
| last_game_id          | integer  | no       | GameBase id of the last successfully launched game.                   |
| last_window_width     | integer  | no       | Last window width in pixels.                                          |
| last_window_height    | integer  | no       | Last window height in pixels.                                         |

#### Example

```toml
last_game_id = 12345
last_window_width = 1280
last_window_height = 800
```

## 6. Controllers

**Purpose**: Defines controller families and device-specific configurations.<br/>
**Location**: `<data-dir>/controllers/` and `<data-dir>/controller-families/`<br/>
**Required**: No<br/>

Controllers and controller families are documented in detail on the [Controllers](Controllers) page. These configurations define:

- **Controller families**: Reusable templates for brands or series of controllers sharing common characteristics.
- **Controller configurations**: Device-specific mappings from OS-level input events to Load!64's [canonical control names](Controllers#24-load64-layer).

See the [Controllers](Controllers) page for complete documentation on the layered controller model, configuration file formats, and merge behavior.

## 7. Profiles

**Purpose**: Defines reusable launch configuration that can be applied to one or more games.<br/>
**Location**: `<data-dir>/profiles/<profile-slug>.toml`<br/>
**Required**: No<br/>

Profiles use the same structure and parameters as the [Launch Configuration File](#82-launch-configuration-file), allowing common settings to be shared across multiple games. This avoids duplication when many games share the same autosave schedules, control mappings, or VICE arguments.

A game may reference one or more profiles from its `launch.toml` configuration as follows:

```toml
profiles = ["two-player", "shmups"]
```

Profiles are applied in array order. Later profiles override earlier ones where conflicts occur. The `default` profile (if it exists) is implicitly applied before all other profiles.

**Supported parameters**: See [Launch Configuration File](#82-launch-configuration-file) for the parameters table. Only parameters marked "Profile: yes" can be defined in profile files.

## 8. Games

Games reside in `games/<game-slug>--<id>/` which contains the following structure:

```
games/
└── <game-slug>--<id>/
    ├── game.toml
    ├── launch.toml    
    ├── library.toml
    ├── media/
    ├── roms/
    └── snapshots/
```

The slug is derived from the game's title and may not be unique. The id is the game's GameBase id.

### 8.1 Game Configuration File

**Purpose**: Provides game metadata (title, publisher, year, etc.) and controls.<br/>
**Location**: `<data-dir>/games/<game-slug>--<id>/game.toml`<br/>
**Required**: Yes<br/>

CLAUDE: Please add the concept of the supported machine(s), e.g. VIC20, C64, C128. These should map to the Load!64 configuration where the binaries must be set. This will be an ordered list, and Load!64 will pick the first installed binary from the list. If there are no installed binaries, the UI should prevent launch and apply appropriate visual treatment. If you can think of a better word than "machines" please do.

#### Parameters

| Name      | Type        | Required | Notes                                                             |
|-----------|-------------|----------|-------------------------------------------------------------------|
| id        | integer     | yes      | GameBase id for the game. Must be unique within the library.      |
| title     | string      | yes      | Display title shown in the UI and used for the game slug.         |
| publisher | string      | no       | Name of the publishing company.                                   |
| year      | integer     | no       | Original release year.                                            |
| genre     | string      | no       | Primary genre classification.                                     |
| notes     | string      | no       | Free-form descriptive notes displayed in the game details view.   |
| ports     | table array | no       | Joystick port assignments as specified in the game's manual.      |
| controls  | table array | no       | Ordered list of control actions used for UI prompts and mappings. |
| cheats    | table array | no       | Memory address cheats that can be applied during gameplay.        |

#### Ports Parameters
| Name          | Type    | Required | Notes                                                                   |
|---------------|---------|----------|-------------------------------------------------------------------------|
| id            | integer | yes      | C64 joystick port number (1 or 2).                                      |
| player        | integer | yes      | Player number associated with this port.                                |

#### Controls Parameters

| Name          | Type    | Required | Notes                                                                                                               |
|---------------|---------|----------|---------------------------------------------------------------------------------------------------------------------|
| id            | string  | yes      | Stable control identifier matching the key reference from the game manual, e.g. `fire` or `space`.                  |
| label         | string  | yes      | Human-readable label shown in UI prompts, e.g. `Fire` or `Pick Up/Drop`.                                            |
| alias         | string  | no       | Alternative identifier for use in launch.toml mappings, e.g. `pick_up` for clarity. Must be unique within the file. |
| display_order | integer | yes      | Determines the display order of this control in the Load!64 UI.                                                      |

#### Cheats Parameters

| Name          | Type        | Required | Notes                                                                                                               |
|---------------|-------------|----------|---------------------------------------------------------------------------------------------------------------------|
| id            | string      | yes      | Stable cheat identifier, e.g. `infinite_lives` or `invincibility`.                                                  |
| label         | string      | yes      | Human-readable label shown in UI, e.g. `Infinite Lives` or `Invincibility`.                                         |
| description   | string      | no       | Detailed explanation of what the cheat does.                                                                         |
| writes        | table array | yes      | Memory writes to perform. Each write specifies an address and value.                                                 |
| display_order | integer     | yes      | Determines the display order of this cheat in the Load!64 UI.                                                        |

#### Cheat Writes Parameters

| Name    | Type    | Required | Notes                                                     |
|---------|---------|----------|-----------------------------------------------------------|
| address | integer | yes      | Memory address to modify (hexadecimal).                   |
| value   | integer | yes      | Value to write to the memory address (0-255).             |

#### Example

```toml
id = 54321
title = "Atic Atac"
publisher = "Ultimate Play The Game"
year = 1983
genre = "Action Adventure"
notes = "Explore Atic Atac castle collecting keys and treasure."

[[ports]]
id = 2
player = 1

[[controls]]
id = "up"
label = "Move Up"
display_order = 1

[[controls]]
id = "down"
label = "Move Down"
display_order = 2

[[controls]]
id = "left"
label = "Move Left"
display_order = 3

[[controls]]
id = "right"
label = "Move Right"
display_order = 4

[[controls]]
id = "fire"
label = "Fire"
display_order = 5

[[controls]]
id = "space"
label = "Pick Up / Drop"
alias = "pick_up"
display_order = 6

[[cheats]]
id = "infinite_lives"
label = "Infinite Lives"
description = "Sets lives counter to 9"
display_order = 1

  [[cheats.writes]]
  address = 0x07e2
  value = 0x09

[[cheats]]
id = "invincibility"
label = "Invincibility"
description = "Disables damage and enables wall pass-through"
display_order = 2

  [[cheats.writes]]
  address = 0x0a40
  value = 0xff

  [[cheats.writes]]
  address = 0x0a41
  value = 0x01

[[cheats]]
id = "max_score"
label = "Max Score"
description = "Sets score to 999999 (writes 6 BCD digits)"
display_order = 3

  [[cheats.writes]]
  address = 0x1200
  value = 0x99

  [[cheats.writes]]
  address = 0x1201
  value = 0x99

  [[cheats.writes]]
  address = 0x1202
  value = 0x99
```

### 8.2 Launch Configuration File

**Purpose**: Assigns controller inputs to game controls; defines VICE arguments and ROM order for multidisk games<br/>
**Location**: `<data-dir>/games/<game-slug>--<id>/launch.toml`<br/>
**Required**: No<br/>

CLAUDE: Please rework the roms parameter so we can have a named list of roms, e.g. "Disk A" => "disk1.d64". Also add VICE's fliplist support.

#### Parameters

| Name      | Type          | Required | Profile | Notes                                                                                                            |
|-----------|---------------|----------|---------|------------------------------------------------------------------------------------------------------------------|
| profiles  | string array  | no       | no      | Names of profiles to apply. Profiles are applied in array order; later profiles override earlier ones.          |
| autosaves | table array   | no       | yes     | Rolling autosave schedules with frequency and retention. See [Autosave snapshots](#861-autosave-snapshots).           |
| controls  | table         | no       | yes     | Maps controller inputs to game control ids or aliases from game.toml.                                            |
| roms      | string array  | no       | no      | ROM filenames in load order for multidisk games. If omitted, uses filesystem order.                              |
| vice_args | string array  | no       | yes     | Additional VICE command line arguments. Prefix with `!` to remove previously accumulated arguments.              |

**Profile column**: Indicates whether this parameter can be defined in a profile file. Parameters marked 'no' can only be specified in the game's launch.toml.

#### Controls Parameters

The `controls` table maps Load!64's [canonical control names](Controllers#24-load64-layer) to game control identifiers defined in game.toml. Keys are canonical control names (e.g. `dpad_up`, `button_south`); values are control ids or aliases from game.toml (e.g. `up`, `fire`, `pick_up`).

#### Autosaves Parameters
| Name      | Type    | Required | Notes                                                                                                   |
|-----------|---------|----------|---------------------------------------------------------------------------------------------------------|
| frequency | string  | yes      | How often to create snapshots. See [Duration Formats](Duration-Formats) for format specification.       |
| retention | string  | yes      | Total history window to retain. See [Duration Formats](Duration-Formats) for format specification.      |
| enabled   | boolean | no       | Enables this autosave schedule. Defaults to `true` if omitted.                                          |

#### VICE argument merging

VICE arguments are merged with the following priority (highest first):

1. The game’s `launch.toml`
2. Referenced profiles
3. The `default` profile
4. The controller configuration
5. The controller family configuration

Removal tokens:

- A token beginning with `!` removes previously accumulated arguments matching that option name.
- The option name is defined as the substring following the leading `-` or `+` up to `=` or end of token.

#### Example

```toml
profiles = ["debug", "shmups"]

[[autosaves]]
frequency = "10s"
retention = "1m"

[[autosaves]]
frequency = "5m"
retention = "1h"
enabled = false

[controls]
dpad_up = "up"
dpad_down = "down"
dpad_left = "left"
dpad_right = "right"
button_south = "fire"
button_west = "pick_up"

roms = [
  "disk-a.d64",
  "disk-b.d64"
]

vice_args = [
  "-autostart-warp",
  "+confirmonexit",
  "!maximized"
]
```

### 8.3 Library Configuration File

**Purpose**: Defines how the game is represented within the Load!64 library view<br/>
**Location**: `<data-dir>/games/<game-slug>--<id>/library.toml`<br/>
**Required**: No<br/>

#### Format

| Name       | Type    | Required | Notes                                                                                                      |
|------------|---------|----------|------------------------------------------------------------------------------------------------------------|
| hidden     | boolean | no       | If `true`, the game is excluded from normal library views. Defaults to `false` if omitted.               |
| sort_title | string  | no       | Overrides the value used for sorting in the library. If omitted, `title` from `game.toml` is used.       |

`sort_title` is typically used where leading articles would otherwise distort ordering, for example `"Eidolon, The"`.

#### Example

```toml
hidden = true
sort_title = "Eidolon, The"
```

### 8.4 Media Files

```
media/
├── cover-thumbnail.png
├── gameplay-screen.png
├── loading-screen.png
└── title-screen.png
```

| File                | Required | Height (px) | Width (px) | Notes                                                          |
| ------------------- | -------- | ----------- | ---------- | -------------------------------------------------------------- |
| cover-thumbnail.png | no       | 360         | 270        | Portrait thumbnail used in carousel and library views.         |
| gameplay-screen.png | no       | 800         | 1280       | In-game screenshot displayed in the game details view.         |
| loading-screen.png  | no       | 800         | 1280       | Screenshot of the original C64 loading screen.                 |
| title-screen.png    | no       | 800         | 1280       | Screenshot of the title screen shown in the game details view. |

When Load!64 loads images, they are scaled proportionally to fit entirely within the specified bounding box, maintaining the original aspect ratio. Images are letterboxed if necessary and centered both vertically and horizontally. Images smaller than the bounding box are centered and upscaled. Load!64 supports both JPEG and PNG formats.
  
### 8.5 ROMs

```
roms/
├── disk1.d64
└── disk2.d64
```

There is no enforced naming convention for game ROMs.

### 8.6 Snapshot Files

```
snapshots/
├── autosave-<frequency>-<index>.vsf
├── autosave-<frequency>-<index>.vsf
├── quickstart.vsf
└── snapshot.vsf
```

The `snapshots/` directory stores VICE snapshot (`.vsf`) files associated with a specific game. Snapshots can be selected from the Load!64 UI when launching a game.

#### 8.6.1 Autosave snapshots

Load!64 can be configured to automatically create rolling autosave snapshots at regular intervals. Each autosave schedule defines a frequency and retention period:

- **Frequency**: How often to create snapshots. See [Duration Formats](Duration-Formats) for supported formats.
- **Retention**: Total history window to retain. See [Duration Formats](Duration-Formats) for supported formats.
- **Rotation**: When retention is exceeded, the oldest snapshot in that schedule is deleted.

Autosave schedules can be defined in both profiles and game-specific launch.toml files. When multiple sources define autosaves, they are merged together. Each schedule can be individually enabled or disabled using the `enabled` flag (defaults to `true` if omitted).

Snapshot filenames follow the pattern: `autosave-<frequency>-<index>.vsf`, where index increments with each new save.

Example:

```toml
[[autosaves]]
frequency = "10s"
retention = "1m"

[[autosaves]]
frequency = "5m"
retention = "1h"
enabled = false
```

#### 8.6.2 quickstart.vsf

`quickstart.vsf` is an optional snapshot intended to start the game in a ready-to-play state, for example at the title screen or the beginning of gameplay. If present, Load!64 offers “Quickstart” as a launch option to bypass intro and loading sequences. Only one `quickstart.vsf` is maintained per game.

#### 8.6.3 snapshot.vsf

`snapshot.vsf` represents a user-created snapshot saved from within VICE or via the Load!64 UI. It has no special behaviour. It is not rotated and is not overwritten automatically. Additional custom `.vsf` files may be created and are treated as ordinary selectable snapshots.

