## 1. Overview

The session stores runtime state scoped to the current application execution. Session data is not persisted to disk and is cleared when LoadC64 exits.

## 2. Fields

| Name          | Type    | Description                                                                          |
|---------------|---------|--------------------------------------------------------------------------------------|
| ports_swapped | boolean | Whether the user has manually swapped joystick port assignments during this session. |

## 3. Experimental Features

### Controller Identification

> **Experimental.** This feature depends on LoadC64 and VICE enumerating USB devices in the same order. That assumption is unverified. The feature should not be built until confirmed.

When two or more controllers are connected, LoadC64 cannot know which physical device is held by which player. To resolve this, LoadC64 prompts players to identify themselves on startup and whenever a new controller is connected.

The rule is: prompt for every controller except one, because the last remaining controller is unambiguously Player 1 (or whichever player has not yet identified themselves).

| Connected controllers | Prompts shown            |
|-----------------------|--------------------------|
| 0                     | None                     |
| 1                     | None — implicitly Player 1 |
| 2                     | Player 1 press a button  |
| 3                     | Player 1, then Player 2  |
| n                     | Players 1 through n−1    |

Each prompt asks one player to press any button on their controller. LoadC64 records which device index fired the event and associates it with that player. The final unidentified controller is assigned to the remaining player by elimination.

This mapping is session-scoped: it is established on startup (or on controller connection) and cleared when LoadC64 exits. It is stored as a `map(player_id → device_index)` in session state.

If the LoadC64 and VICE device indices agree, LoadC64 can use this mapping to assign physical controllers to the correct C64 joystick ports when launching a game. If they do not agree, the assignment will be wrong and the feature must be disabled or redesigned.
