## 1. Overview

```
┌──────────────────────────┐            ┌────────────────────────────────────────┐                    ┌───────────────────────────────┐
│                          │╲           │                                        │╲                   │                               │
│    ControlAssignment     │─○─────────┼│              GameControl               │─○─────────────────┼│             Game              │
│                          │╱           │                                        │╱                   │                               │
└──────────────────────────┘            └────────────────────────────────────────┘                    └───────────────────────────────┘
             ╲│╱                                             ┼                                                        │
              ○                                              │                                                        │
              │                                              │                                                        │
              │                                              ○                                                        ○
              │                                             ╱│╲                                                      ╱│╲
              │                   ┌─────────────────────────────────────────────────────┐           ┌───────────────────────────────────┐
              │                   │                                                     │╲          │                                   │
              └─────────────────○┼│                    PlayerControl                    │─○────────┼│              Player               │
                                  │                                                     │╱          │                                   │
                                  ├─────────────────────────────────────────────────────┤           ├───────────────────────────────────┤
                                  │ id: integer [pk]                                    │           │ id: integer [pk]                  │
                                  │ game_control_id: integer [fk, unique(1),  required] │           │ game_id: integer [fk]             │
                                  │ player_id: integer [fk, unique(1), required]        │           │ port: integer [unique per game]   │
                                  └─────────────────────────────────────────────────────┘           └───────────────────────────────────┘
```

A `PlayerControl` assigns a [game control](Game-Controls) to a player. A game control can be assigned to multiple players — for example, both Player 1 and Player 2 will each need a mapping for `"fire"`. Each player may have at most one assignment per game control (composite unique constraint on `game_control_id` and `player_id`).

Each `PlayerControl` may have zero or more `ControlAssignment` rows specifying the physical buttons for that player — for example, Player 1 maps `"fire"` to `button_south` while Player 2 maps it to `button_east`.

A `Player` represents a player slot for a game. Joystick players have a port number identifying which joystick port they use; keyboard or other input players have no port. Port numbers are unique per game where set.

## 2. Tables

### Player

| Field   | Type    | PK  | FK      | Nullable | Unique          | Description                                                                              |
|---------|---------|-----|---------|----------|-----------------|------------------------------------------------------------------------------------------|
| id      | integer | yes |         |          |                 | Surrogate primary key.                                                                   |
| game_id | integer |     | Game.id |          |                 | The game this player slot belongs to.                                                    |
| port    | integer |     |         | yes      | unique(game_id) | Port number. Null for keyboard or other input players. Unique within the game where set. |

### PlayerControl

| Field           | Type    | PK  | FK             | Nullable | Unique | Description                              |
|-----------------|---------|-----|----------------|----------|--------|------------------------------------------|
| id              | integer | yes |                |          |        | Surrogate primary key.                   |
| game_control_id | integer |     | GameControl.id |          | 1      | The game control being assigned.         |
| player_id       | integer |     | Player.id      |          | 1      | The player this control is assigned to.  |

## 3. Example

IK+ is a two-player game. Both players share the same game controls (`up`, `down`, `left`, `right`, `fire`) but each maps them to different physical buttons. Player 1 maps `fire` to `button_south`, Player 2 maps `fire` to `button_east`.

**game_control**

| id | game_id | machine_key | joystick_action | description |
|----|---------|-------------|-----------------|-------------|
| 1  | 4       | null        | up              | Move up     |
| 2  | 4       | null        | down            | Move down   |
| 3  | 4       | null        | left            | Move left   |
| 4  | 4       | null        | right           | Move right  |
| 5  | 4       | null        | fire            | Attack      |

**player**

| id | game_id | port |
|----|---------|------|
| 1  | 4       | 1    |
| 2  | 4       | 2    |

**player_control**

| id | game_control_id | player_id |
|----|-----------------|-----------|
| 1  | 1               | 1         |
| 2  | 2               | 1         |
| 3  | 3               | 1         |
| 4  | 4               | 1         |
| 5  | 5               | 1         |
| 6  | 1               | 2         |
| 7  | 2               | 2         |
| 8  | 3               | 2         |
| 9  | 4               | 2         |
| 10 | 5               | 2         |

**control_assignment**

| id | game_control_id | player_control_id | canonical_name |
|----|-----------------|-------------------|----------------|
| 1  | null            | 1                 | dpad_up        |
| 2  | null            | 2                 | dpad_down      |
| 3  | null            | 3                 | dpad_left      |
| 4  | null            | 4                 | dpad_right     |
| 5  | null            | 5                 | button_south   |
| 6  | null            | 6                 | dpad_up        |
| 7  | null            | 7                 | dpad_down      |
| 8  | null            | 8                 | dpad_left      |
| 9  | null            | 9                 | dpad_right     |
| 10 | null            | 10                | button_east    |

*Player 1 fire → button_south; Player 2 fire → button_east; directional controls shared*
