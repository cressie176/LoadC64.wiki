## 1. Overview

```
┌────────────────────────────────────────────────────────────────────────────────────────────────┐                 ┌─────────────────────┐
│                                                                                                │╲                │                     │
│                                       ControlAssignment                                        │─○─────────────○┼│     GameControl     │
│                                                                                                │╱                │                     │
├────────────────────────────────────────────────────────────────────────────────────────────────┤                 └─────────────────────┘
│ id: integer [pk]                                                                               │                 ┌─────────────────────┐
│ game_control_id: integer [fk]                                                                  │╲                │                     │
│ player_control_id: integer [fk]                                                                │─○─────────────○┼│    PlayerControl    │
│ canonical_name: canonical_control_names [unique(GameControl), unique(PlayerControl), required] │╱                │                     │
└────────────────────────────────────────────────────────────────────────────────────────────────┘                 └─────────────────────┘
```

A `ControlAssignment` binds a canonical controller button to either a [game control](Game-Controls) or a [player control](Player-Controls). The `canonical_name` identifies which physical button is assigned. Exactly one of `game_control_id` or `player_control_id` must be set (check constraint).

General controls (e.g. `"pause"`, `"start_1_player"`) are assigned directly via `game_control_id`. Player-specific controls (e.g. `"fire"` for Player 1) are assigned via `player_control_id` — the game control is reachable via `PlayerControl.game_control_id` and is not duplicated here.

## 2. Canonical Control Names

The `canonical_control_names` enum defines the set of valid values for controller button and axis identifiers used throughout Load!64.

| Value             | Label              | Description                         |
|-------------------|--------------------|-------------------------------------|
| button_south      | Button South       | Face button south (e.g. A/Cross)    |
| button_east       | Button East        | Face button east (e.g. B/Circle)    |
| button_west       | Button West        | Face button west (e.g. X/Square)    |
| button_north      | Button North       | Face button north (e.g. Y/Triangle) |
| dpad_up           | D-Pad Up           | D-pad up                            |
| dpad_down         | D-Pad Down         | D-pad down                          |
| dpad_left         | D-Pad Left         | D-pad left                          |
| dpad_right        | D-Pad Right        | D-pad right                         |
| left_shoulder     | Left Shoulder      | Left shoulder button (L1)           |
| right_shoulder    | Right Shoulder     | Right shoulder button (R1)          |
| left_trigger      | Left Trigger       | Left trigger (L2)                   |
| right_trigger     | Right Trigger      | Right trigger (R2)                  |
| left_stick_x      | Left Stick X       | Left thumbstick horizontal axis     |
| left_stick_y      | Left Stick Y       | Left thumbstick vertical axis       |
| left_stick_press  | Left Stick Press   | Left thumbstick click (L3)          |
| right_stick_x     | Right Stick X      | Right thumbstick horizontal axis    |
| right_stick_y     | Right Stick Y      | Right thumbstick vertical axis      |
| right_stick_press | Right Stick Press  | Right thumbstick click (R3)         |
| start             | Start              | Start button                        |
| back              | Back               | Back / Select button                |

## 3. Default Assignments

Load!64 hardcodes the following default assignments. These are applied automatically and do not require explicit `ControlAssignment` rows.

| Game control | Canonical name |
|--------------|----------------|
| up           | dpad_up        |
| down         | dpad_down      |
| left         | dpad_left      |
| right        | dpad_right     |
| fire         | button_south   |
| space        | button_west    |

Beyond these, C64 games are too inconsistent to define further defaults.

## 4. Tables

### ControlAssignment

Exactly one of `game_control_id` or `player_control_id` must be set (check constraint).

| Field             | Type                    | PK  | FK               | Nullable | Unique                                             | Description                                                                                       |
|-------------------|-------------------------|-----|------------------|----------|----------------------------------------------------|---------------------------------------------------------------------------------------------------|
| id                | integer                 | yes |                  |          |                                                    | Surrogate primary key.                                                                            |
| game_control_id   | integer                 |     | GameControl.id   | yes      |                                                    | The general game control this assignment belongs to. Null if this is a player control assignment. |
| player_control_id | integer                 |     | PlayerControl.id | yes      |                                                    | The player control this assignment belongs to. Null if this is a general game control assignment. |
| canonical_name    | canonical_control_names |     |                  |          | unique(game_control_id), unique(player_control_id) | The canonical controller button assigned (e.g. `"button_south"`). Unique within its owner.        |

## 5. Example

IK+ — Player 1 maps `fire` to `button_south`, Player 2 maps `fire` to `button_east`. `pause` is a general control mapped to `start` regardless of player.

**control_assignment**

| id | game_control_id | player_control_id | canonical_name |
|----|-----------------|-------------------|----------------|
| 1  | null            | 5                 | button_south   |
| 2  | null            | 10                | button_east    |
| 3  | 7               | null              | start          |
