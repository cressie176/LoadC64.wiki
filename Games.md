## 1. Overview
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

## 2. Configuration Files

Each game directory contains up to three TOML configuration files:

- **[game.toml](Game-Configuration-File)** - Game metadata, controls, and cheats (required)
- **[launch.toml](Launch-Configuration-File)** - Controller mappings, VICE arguments, and ROM order (optional)
- **[library.toml](Library-Configuration-File)** - Library display settings (optional)
