## 1. Overview

The session stores runtime state scoped to the current application execution. Session data is not persisted to disk and is cleared when LoadC64 exits.

## 2. Fields

| Name                    | Type                        | Description                                                                                                                                                |
|-------------------------|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ports_swapped           | boolean                     | Whether the user has manually swapped joystick port assignments during this session.                                                                       |
| controller_assignments  | map(player_id → device_index) | Runtime mapping from player to physical controller, established when each player presses a button at game launch. Cleared when the game session ends. |
