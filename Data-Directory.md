The Load!64 data directory contains all application data, including configuration files, game libraries, controller mappings, and cached state.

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

## load64.toml

**Purpose**: Main configuration file defining application and emulator settings.<br/>
**Type**: Configuration file<br/>
**Required**: Yes<br/>

Defines platform binaries (VICE emulator paths), logging settings, and other user-configurable options required to run Load!64. See [Configuration](Configuration#1-load64-configuration-file) for detailed parameters.

## cache/

**Purpose**: Stores optimized library data for fast application startup.<br/>
**Type**: Directory containing derived data files<br/>
**Required**: Yes (auto-created)<br/>

Contains serialized library data and fingerprint index used to validate cache freshness. If the cache becomes stale or invalid, Load!64 rebuilds it by running the [audit process](Audit).

```
cache/
├── library.data
└── library-index.toml
```

- **library.data**: Binary serialized game library model for fast runtime querying
- **library-index.toml**: Deterministic fingerprint of source files for cache validation

See [Audit](Audit#cache) for detailed information on cache files and how they are generated.

## controllers/

**Purpose**: Device-specific controller configurations.<br/>
**Type**: Directory containing per-device TOML files<br/>
**Required**: No<br/>

Maps OS-level input events (buttons, axes) to Load!64's canonical control names for specific controller devices. Each file corresponds to one physical controller model.

See [Controllers](Controllers) for complete documentation on the controller system architecture and configuration format.

## controller-families/

**Purpose**: Reusable controller configuration templates.<br/>
**Type**: Directory containing shared TOML files<br/>
**Required**: No<br/>

Defines common characteristics for brands or series of controllers. Individual controller configurations can reference a family to inherit shared mappings and reduce duplication.

See [Controllers](Controllers) for complete documentation on the controller family system.

## games/

**Purpose**: Game library with metadata, ROMs, snapshots, and launch configurations.<br/>
**Type**: Directory containing per-game subdirectories<br/>
**Required**: Yes (auto-created)<br/>

Each game resides in a subdirectory named `<game-slug>--<id>/` containing:

```
games/
└── <game-slug>--<id>/
    ├── game.toml          # Game metadata and controls
    ├── launch.toml        # Launch configuration and controller mappings
    ├── library.toml       # Library display settings
    ├── media/             # Screenshots and cover art
    ├── roms/              # Game disk/tape images
    └── snapshots/         # VICE save states
```

### Subdirectory Overview

- **game.toml**: Required file defining game metadata (title, publisher, year), platform compatibility, control definitions, and cheat codes
- **launch.toml**: Optional file mapping controller inputs to game controls, defining ROM load order, autosave schedules, and VICE arguments
- **library.toml**: Optional file controlling game visibility and sort order in the library view
- **media/**: Optional directory containing cover thumbnails and screenshot images (PNG/JPEG). See [Media](Media) for file specifications.
- **roms/**: Required directory containing game disk images (`.d64`) or tape images. See [ROMs](ROMs) for supported formats and configuration.
- **snapshots/**: Optional directory storing VICE save state files (`.vsf`) including autosaves, quickstart snapshots, and user saves. See [Snapshots](Snapshots) for detailed information.

See [Configuration](Configuration#4-games) for detailed parameter specifications for each file.

## profiles/

**Purpose**: Reusable launch configurations shared across multiple games.<br/>
**Type**: Directory containing profile TOML files<br/>
**Required**: No<br/>

Profiles use the same structure as game-specific `launch.toml` files, allowing common settings (autosave schedules, control mappings, VICE arguments) to be defined once and referenced by multiple games.

Filename format: `<profile-slug>.toml`

Special behavior:
- The `default` profile is automatically applied to all games before other profiles
- Games can reference multiple profiles which are merged in declaration order

See [Configuration](Configuration#3-profiles) for detailed information.

## state/

**Purpose**: Application runtime state persistence.<br/>
**Type**: Directory containing state file<br/>
**Required**: Yes (auto-created)<br/>

Stores transient application state that persists between sessions, such as the last launched game and window dimensions.

```
state/
└── state.toml
```

- **state.toml**: Stores last game ID, window width, and window height

See [State](State) for detailed information on state persistence and parameters.
