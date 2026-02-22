## Session

The session stores runtime state that is scoped to the current application execution. Session data is not persisted to disk and is cleared when Load!64 exits.

### Parameters

| Name                   | Type    | Notes                                                                                           |
|------------------------|---------|-------------------------------------------------------------------------------------------------|
| ports_swapped          | boolean | Indicates whether the user has manually swapped joystick port assignments during this session. |

### Purpose

Session state is distinct from the persistent state stored in `state/state.toml`. While persistent state tracks information across application restarts (e.g., last played game), session state tracks ephemeral runtime information that is only relevant during the current execution.
