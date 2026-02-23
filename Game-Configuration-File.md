## 1. Overview
```
games/
└── <game-slug>--<id>/
    └── game.toml
```

**Required**: Yes<br/>
**Auto-generated**: No<br/>

Provides game metadata (title, publisher, year, etc.) and controls.

## 2. Parameters

| Name      | Type        | Required | Notes                                                             |
|-----------|-------------|----------|-------------------------------------------------------------------|
| id        | integer     | yes      | GameBase id for the game. Must be unique within the library.      |
| title     | string      | yes      | Display title shown in the UI and used for the game slug.         |
| publisher | string      | no       | Name of the publishing company.                                   |
| year      | integer     | no       | Original release year.                                            |
| genre     | string      | no       | Primary genre classification.                                     |
| platforms | string array| no       | Ordered list of compatible platforms (e.g., `["c64", "c128"]`). Load!64 uses the first installed platform. |
| notes     | string      | no       | Free-form descriptive notes displayed in the game details view.   |
| ports     | table array | no       | Joystick port assignments as specified in the game's manual.      |
| controls  | table array | no       | Ordered list of control actions used for UI prompts and mappings. |
| roms      | table array | no       | Named ROM list for multi-disk games. Each entry has a display name and filename. |

**Platform selection**: Load!64 evaluates platforms in array order and selects the first one with a configured VICE binary in `load64.toml`. If no binaries are installed, the game is marked as unlaunchable in the UI with appropriate visual treatment (grayed out, disabled launch button, warning message).

## 2.1. Ports Parameters

| Name          | Type    | Required | Notes                                                                   |
|---------------|---------|----------|-------------------------------------------------------------------------|
| id            | integer | yes      | C64 joystick port number (1 or 2).                                      |
| player        | integer | yes      | Player number associated with this port.                                |

## 2.2. ROMs Parameters

| Name     | Type   | Required | Notes                                                          |
|----------|--------|----------|----------------------------------------------------------------|
| name     | string | yes      | Display name shown in Load!64 UI (e.g., "Disk A", "Side 1").  |
| filename | string | yes      | ROM filename in the game's roms/ directory.                    |

Load!64 attaches only the first ROM at launch. Users can swap disks during gameplay via Load!64's UI using the [VICE TCP Monitor](VICE-TCP-Monitor#8-swap-disks-named-roms) detach/attach commands.

## 2.3. Controls Parameters

| Name          | Type    | Required | Notes                                                                                                               |
|---------------|---------|----------|---------------------------------------------------------------------------------------------------------------------|
| id            | string  | yes      | Stable control identifier matching the key reference from the game manual, e.g. `fire` or `space`.                  |
| label         | string  | yes      | Human-readable label shown in UI prompts, e.g. `Fire` or `Pick Up/Drop`.                                            |
| alias         | string  | no       | Alternative identifier for use in launch.toml mappings, e.g. `pick_up` for clarity. Must be unique within the file. |
| display_order | integer | yes      | Determines the display order of this control in the Load!64 UI.                                                      |

## 3. Example

```toml
id = 54321
title = "Atic Atac"
publisher = "Ultimate Play The Game"
year = 1983
genre = "Action Adventure"
platforms = ["c64"]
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

[[roms]]
name = "Disk A"
filename = "disk-a.d64"

[[roms]]
name = "Disk B"
filename = "disk-b.d64"
```
