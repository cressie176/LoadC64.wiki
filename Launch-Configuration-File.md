## 1. Purpose and Location

**Purpose**: Assigns controller inputs to game controls; defines VICE arguments and ROM order for multidisk games<br/>
**Location**: `<data-dir>/games/<game-slug>--<id>/launch.toml`<br/>
**Required**: No<br/>

## 2. Parameters

| Name      | Type          | Required | Profile | Notes                                                                                                            |
|-----------|---------------|----------|---------|------------------------------------------------------------------------------------------------------------------|
| profiles  | string array  | no       | no      | Names of profiles to apply. Profiles are applied in array order; later profiles override earlier ones.          |
| autosaves | table array   | no       | yes     | Rolling autosave schedules with frequency and retention. See [Snapshots](Snapshots#autosave-snapshots).     |
| controls  | table         | no       | yes     | Maps controller inputs to game control ids or aliases from game.toml.                                            |
| roms      | table array   | no       | no      | Named ROM list for multi-disk games. Each entry has a display name and filename.                                 |
| vice_args | string array  | no       | yes     | Additional VICE command line arguments. Prefix with `!` to remove previously accumulated arguments.              |

**Profile column**: Indicates whether this parameter can be defined in a profile file. Parameters marked 'no' can only be specified in the game's launch.toml.

## 2.1. Controls Parameters

The `controls` table maps Load!64's [canonical control names](Controllers#24-load64-layer) to game control identifiers defined in game.toml. Keys are canonical control names (e.g. `dpad_up`, `button_south`); values are control ids or aliases from game.toml (e.g. `up`, `fire`, `pick_up`).

## 2.2. ROMs Parameters

| Name     | Type   | Required | Notes                                                          |
|----------|--------|----------|----------------------------------------------------------------|
| name     | string | yes      | Display name shown in Load!64 UI (e.g., "Disk A", "Side 1").  |
| filename | string | yes      | ROM filename in the game's roms/ directory.                    |

Load!64 attaches only the first ROM at launch. Users can swap disks during gameplay via Load!64's UI using the [VICE TCP Monitor](VICE-TCP-Monitor#8-swap-disks-named-roms) detach/attach commands.

## 2.3. Autosaves Parameters

| Name      | Type    | Required | Notes                                                                                                   |
|-----------|---------|----------|---------------------------------------------------------------------------------------------------------|
| frequency | string  | yes      | How often to create snapshots. See [Duration Formats](Duration-Formats) for format specification.       |
| retention | string  | yes      | Total history window to retain. See [Duration Formats](Duration-Formats) for format specification.      |
| enabled   | boolean | no       | Enables this autosave schedule. Defaults to `true` if omitted.                                          |

## 3. VICE Argument Merging

VICE arguments are merged with the following priority (highest first):

1. The game's `launch.toml`
2. Referenced profiles
3. The `default` profile
4. The controller configuration
5. The controller family configuration

Removal tokens:

- A token beginning with `!` removes previously accumulated arguments matching that option name.
- The option name is defined as the substring following the leading `-` or `+` up to `=` or end of token.

## 4. Example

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

[[roms]]
name = "Disk A"
filename = "disk-a.d64"

[[roms]]
name = "Disk B"
filename = "disk-b.d64"

vice_args = [
  "-autostart-warp",
  "+confirmonexit",
  "!maximized"
]
```
