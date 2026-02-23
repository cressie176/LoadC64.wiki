## 1. Overview
```
games/
└── <game-slug>--<id>/
    └── launch.toml
```

**Required**: No<br/>
**Auto-generated**: No<br/>

Assigns controller inputs to game controls; defines VICE arguments for game-specific emulator settings.

## 2. Parameters

| Name      | Type          | Required | Profile | Notes                                                                                                            |
|-----------|---------------|----------|---------|------------------------------------------------------------------------------------------------------------------|
| profiles  | string array  | no       | no      | Names of profiles to apply. Profiles are applied in array order; later profiles override earlier ones.          |
| autosaves | table array   | no       | yes     | Rolling autosave schedules with frequency and retention. See [Snapshots](Snapshots#autosave-snapshots).     |
| controls  | table         | no       | yes     | Maps controller inputs to game control ids or aliases from game.toml.                                            |
| vice_args | string array  | no       | yes     | Additional VICE command line arguments. See [VICE Argument Merging](VICE-Argument-Merging) for merging rules.    |

**Profile column**: Indicates whether this parameter can be defined in a profile file. Parameters marked 'no' can only be specified in the game's launch.toml.

## 3. Controls Parameters

The `controls` table maps Load!64's [canonical control names](Controllers#24-load64-layer) to game control identifiers defined in game.toml. Keys are canonical control names (e.g. `dpad_up`, `button_south`); values are control ids or aliases from game.toml (e.g. `up`, `fire`, `pick_up`).

## 4. Autosaves Parameters

| Name      | Type    | Required | Notes                                                                                                   |
|-----------|---------|----------|---------------------------------------------------------------------------------------------------------|
| frequency | string  | yes      | How often to create snapshots. See [Duration Formats](Duration-Formats) for format specification.       |
| retention | string  | yes      | Total history window to retain. See [Duration Formats](Duration-Formats) for format specification.      |
| enabled   | boolean | no       | Enables this autosave schedule. Defaults to `true` if omitted.                                          |

## 5. Example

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

vice_args = [
  "-autostart-warp",
  "+confirmonexit",
  "!maximized"
]
```
