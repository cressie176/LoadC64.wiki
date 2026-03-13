## 1. Overview

```
┌─────────────────────────┐            ┌──────────────────────────────────────────────────────────┐             ┌────────────────────────┐
│                         │╲           │                                                          │╲            │                        │
│    ControlAssignment    │─○─────────┼│                       GameControl                        │─○──────────┼│          Game          │
│                         │╱           │                                                          │╱            │                        │
└─────────────────────────┘            ├──────────────────────────────────────────────────────────┤             └────────────────────────┘
                                       │ id: integer [pk]                                         │
                                       │ game_id: integer [fk, required]                          │
                                       │ machine_key: machine_keys [unique(Game)]                 │
                                       │ joystick_action: joystick_actions [unique(Game)]         │
                                       │ description: text                                        │
                                       └──────────────────────────────────────────────────────────┘
                                                                    ┼
                                                                    │
                                                                    │
                                                                    ○
                                                                   ╱│╲
                                                       ┌─────────────────────────┐
                                                       │                         │
                                                       │      PlayerControl      │
                                                       │                         │
                                                       └─────────────────────────┘
```

Game controls define the named inputs a game exposes. They fall into two categories:

- **Player controls** — inputs tied to a specific player, assigned to players via `PlayerControl` records. These use `joystick_action` (e.g. `up`, `fire`) or `machine_key` (e.g. `z`, `space`).
- **General controls** — game-wide inputs not tied to any player, such as `f1` to start a one-player game, or `commodore` for smartbomb. These always use `machine_key`.

Exactly one of `machine_key` or `joystick_action` must be set (check constraint). A `ControlAssignment` may optionally assign a canonical controller button to a game control, allowing the user to trigger it from a gamepad. If no `ControlAssignment` exists for a `machine_key` control, it can only be triggered from the keyboard. If no `ControlAssignment` exists for a `joystick_action` control, the joystick port has no mapping for that action.

## 2. Enums

### joystick_actions

| Value | Description                              |
|-------|------------------------------------------|
| up    | Joystick up                              |
| down  | Joystick down                            |
| left  | Joystick left                            |
| right | Joystick right                           |
| fire  | Joystick fire button                     |
| space | Space bar (second action / pick up etc.) |

### machine_keys

See [Key Mappings](Key-Mappings#2-enums) for valid values.

## 3. Default Game Controls

Load!64 applies the following defaults at runtime for any `joystick_action` not explicitly defined in the database for a given game. Each default also has a corresponding default `ControlAssignment` (see [Control Assignments](Control-Assignments#3-default-assignments)).

| joystick_action | description |
|-----------------|-------------|
| up              | Move up     |
| down            | Move down   |
| left            | Move left   |
| right           | Move right  |
| fire            | Fire        |
| space           | Space       |

## 4. Tables

### GameControl

Exactly one of `machine_key` or `joystick_action` must be set (check constraint).

| Field           | Type             | PK  | FK      | Nullable | Unique          | Description                                                                                                                                                               |
|-----------------|------------------|-----|---------|----------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id              | integer          | yes |         |          |                 | Surrogate primary key.                                                                                                                                                    |
| game_id         | integer          |     | Game.id |          |                 | The game this control belongs to.                                                                                                                                         |
| machine_key     | machine_keys     |     |         | yes      | unique(game_id) | The machine keyboard key that triggers this control (e.g. `"f1"`). Where a key serves multiple purposes, combine them in the description (e.g. `"Start Game / Attack"`).  |
| joystick_action | joystick_actions |     |         | yes      | unique(game_id) | The joystick action that triggers this control (e.g. `"fire"`). Where an action serves multiple purposes, combine them in the description (e.g. `"Start Game / Attack"`). |
| description     | text             |     |         | yes      |                 | Human-readable description of what this control does.                                                                                                                     |

## 5. Example

Atic Atac — player controls for movement and actions, machine keys for game-wide controls. F1 is also mapped to the start button so the user can start without touching the keyboard.

**game_control**

| id | game_id | machine_key | joystick_action | description         |
|----|---------|-------------|-----------------|---------------------|
| 1  | 1       | null        | up              | Move up             |
| 2  | 1       | null        | down            | Move down           |
| 3  | 1       | null        | left            | Move left           |
| 4  | 1       | null        | right           | Move right          |
| 5  | 1       | null        | fire            | Attack              |
| 6  | 1       | null        | space           | Pick up / drop item |
| 7  | 1       | f1          | null            | Start 1 Player Game |
| 8  | 1       | f2          | null            | Start 2 Player Game |

**control_assignment**

| id | game_control_id | player_control_id | canonical_name |
|----|-----------------|-------------------|----------------|
| 1  | 7               | null              | start          |
| 2  | null            | 1                 | dpad_up        |
| 3  | null            | 2                 | dpad_down      |
| 4  | null            | 3                 | dpad_left      |
| 5  | null            | 4                 | dpad_right     |
| 6  | null            | 5                 | button_south   |
| 7  | null            | 6                 | button_west    |
