## 1. Data Directory Structure

The Load!64 data directory contains the following structure:

```
Load64/
├── load64.toml
├── cache/
├── controllers/
├── games/
├── profiles/
└── state/
```

## 2. Initialisation

CLAUDE: Can you improve this section

On application startup Load!64 behaves as follows:

1. Validates the data directory structure. If the structure is missing or invalid:
   - Creates or repairs the directory structure
2. Validates the load64.toml file. If the file is missing or invalid:
   - Asks the user for any missing configuration.
   - Persists captured configuration to load64.toml.
3. Indexes the game library.
4. Loads the game library data from the cache. If the cache is stale, missing or invalid:
   - Audits the game library and caches it

## 3. Load64 Configuration File

**Purpose**: Defines the user configurable application and emulator settings required to run Load!64.<br/>
**Location**: `<data-dir>/load.toml`<br/>
**Required**: Yes<br/>

#### Parameters

| Name             | Type   | Required | Notes                                                                 |
|------------------|--------|----------|-----------------------------------------------------------------------|
| vice_x64sc_path  | string | yes      | Absolute path to the VICE x64sc binary.                               |
| log_level        | string | no       | One of: `trace`, `debug`, `info`, `warn`, `error`                     |
| log_file         | string | no       | An absolute or relative file path for capturing log output            |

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
    - `games/*/game.toml`
    - `games/*/library.toml`
    - `games/*/roms/*`
    - `games/*/media/*`

2. Record each files path, size and mtime.
3. Sort the file records by `path` in ascending lexicographic order.
4. Build canonical string in the format `<path>\0<size>\0<mtime>\n`
5. Compute a blake3 hash of the resulting byte sequence.
6. Convert the hash to a lowercase hexadecimal string
7. Persist the algorithm version, hash algorithm used and digest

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

## 6. Profiles

**Purpose**: Defines reusable launch configuration that can be applied to one or more games.<br/>
**Location**: `<data-dir>/profiles/<profile-slug>.toml`<br/>
**Required**: No<br/>

A game may reference one or more profiles from it's `launch.toml` configuration as follows:

```toml
profiles = ["two-player", "shmups"]
```

Profiles are applied in array order. Later profiles override earlier ones where conflicts occur. The default profile is implicitly applied before all other profiles. See the [Launch Configuration File](#72-launch-configuration-file) documentation for parameters.

## 7. Games

Games reside in `games/<game-slug>--<id>/` which contains the following structure

```
games/
└── <game-slug>--<id>/
    ├── game.toml
    ├── launch.toml    
    ├── library.toml
    ├── mappings/
    ├── media/
    ├── roms/
    └── snapshots/
```

The slug is derived from the game's title and may not be unique. The id is the game's GameBase id.

### 7.1. Game Configuration File

**Purpose**: Provides game metadata (title, publisher, year, etc.) and controls<br/>
**Location**: `<data-dir>/games/<game-slug>--<id>/game.toml`<br/>
**Required**: Yes<br/>

#### Parameters

| Name      | Type        | Required | Notes                                                             |
|-----------|-------------|----------|-------------------------------------------------------------------|
| id        | integer     | yes      | GameBase id for the game. Must be unique within the library.      |
| title     | string      | yes      | Display title shown in the UI and used for the game slug.         |
| publisher | string      | no       | Name of the publishing company.                                   |
| year      | integer     | no       | Original release year.                                            |
| genre     | string      | no       | Primary genre classification.                                     |
| notes     | string      | no       | Free-form descriptive notes displayed in the game details view.   |
| ports     | table array | no       | CLAUDE: TODO   |
| controls  | table array | no       | Ordered list of control actions used for UI prompts and mappings. |

#### Ports Parameters
| Name          | Type    | Required | Notes                                                                   |
|---------------|---------|----------|-------------------------------------------------------------------------|
| id            | integer | yes      | CLAUDE: TODO  |
| player        | integer | yes       | CLAUDE: TODO |

#### Controls Parameters

| Name          | Type    | Required | Notes                                                                    |
|---------------|---------|----------|--------------------------------------------------------------------------|
| id            | string  | yes      | Stable control identifier, e.g. `fire` or `space`. (CLAUDE: Improve)     |
| label         | string  | yes      | Human-readable label shown in UI prompts, e.g. `Fire` or `Pick Up/Drop`. |
| alias         | string  | no       | CLAUDE: TODO. e.g. `pick_up`. Must be unique within the file.            |
| display_order | integer | yes      | The order in which this control should be treated by the Load64 UI.      |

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
```

### 7.2 Launch Configuration File

**Purpose**: Assigns controller inputs to game controls; defines VICE arguments and ROM order for multidisk games<br/>
**Location**: `<data-dir>/games/<game-slug>--<id>/launch.toml`<br/>
**Required**: No<br/>

#### Parameters

CLAUDE: Improve the notes. They should be short but helpful. Please review the parameter names and examples, I am not sure they are consistent.

| Name      | Type          | Required | Profile | Notes                                                                                                            |
|-----------|---------------|----------|---------|------------------------------------------------------------------------------------------------------------------|
| autosaves | table array   | no       | yes     | Named autosave schedules keyed by frequency (e.g. `10s`, `5m`). See [Section 7.6.1 Autosave snapshots](#761-autosave-snapshots). |
| profiles  | string array  | no       | no      | Names of profiles to apply. Profiles are applied in array order; later profiles override earlier ones.          |
| controls | table         | no       | yes     | CLAUDE: TODO |
| roms      | string array  | no       | no      | ROM order for multidisk games. If omitted, Load64 enumerates `roms/` in filesystem order.                       |
| vice_args | string array  | no       | yes     | Additional VICE command line arguments. If a token begins with `!` it removes previously accumulated arguments matching that option name. |

CLAUDE: TODO at Controls Parameters (see the example)

#### Autosaves Parameters
| Name      | Type    | Required | Notes                                                                 |
|-----------|---------|----------|-----------------------------------------------------------------------|
| retention | string  | yes      | Total history window to retain, e.g. `1m`, `1h`.                      |
| enabled   | boolean | no       | Enables this autosave schedule. Defaults to `true` if omitted.        |

#### VICE argument merging

VICE arguments are merged with the following priority (highest first):

1. The game’s `launch.toml`
2. Referenced profiles
3. The default profile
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

## 7.3 library.toml

**Purpose**: Defines how the game is represented within the Load64 library view<br/>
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

### 7.4 Media files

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

At load time, the image is scaled proportionally so that it fits entirely within a bounding box of the specified size. This results in consistent visual height in portrait carousels while preserving original artwork. Images smaller than the bounding box are centred and upscaled. Default images will be used if necessary. Load!64 supports both jpeg and png formats.
  
### 7.5 Roms

```
roms/
├── disk1.d64
└── disk2.d64
```

There is no enforced naming convention for game roms.

### 7.6 Snapshots

```
snapshots/
├── autosave-<frequency>-<index>.vsf
├── autosave-<frequency>-<index>.vsf
├── quickstart.vsf
└── snapshot.vsf
```

The `snapshots/` directory stores VICE snapshot (`.vsf`) files associated with a specific game. Snapshots can be selected from the Load64 UI when launching a game.

#### 7.6.1 Autosave snapshots

CLAUDE: TODO - Improve this section. Explain the rotation. Mention the enabled flag. Describe the merge behaviour (autosaves can be specified in profiles too)

Load64 can be configured to automatically create rolling autosave snapshots at regular intervals. Autosave schedules are defined using named tables under `autosaves`, where the table name represents the save frequency.

Example:

```toml
[[autosaves]]
frequency = "10s"
retention = "1m"

[[autosaves]]
frequency = "5m"
retention = "1h"
```

#### 7.6.2 quickstart.vsf

`quickstart.vsf` is an optional snapshot intended to start the game in a ready-to-play state, for example at the title screen or the beginning of gameplay. If present, Load64 offers “Quickstart” as a launch option to bypass intro and loading sequences. Only one `quickstart.vsf` is maintained per game.

#### 7.6.3 snapshot.vsf

`snapshot.vsf` represents a user-created snapshot saved from within VICE or via the Load64 UI. It has no special behaviour. It is not rotated and is not overwritten automatically. Additional custom `.vsf` files may be created and are treated as ordinary selectable snapshots.

