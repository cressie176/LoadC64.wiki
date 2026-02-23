# State

Load!64 persists application state between sessions to provide continuity and restore user preferences.

## Location

```
state/
└── state.toml
```

**File path**: `<data-dir>/state/state.toml`<br/>
**Format**: TOML configuration file<br/>
**Required**: Yes (auto-created)<br/>

## Purpose

The state file captures transient application data that changes during runtime but should persist across sessions. Unlike configuration files which define how the application should behave, the state file records what the application was doing when it last closed.

## Lifecycle

- **Creation**: Automatically created on first application launch if missing
- **Updates**: Written whenever tracked state changes (e.g., game launch, window resize)
- **Persistence**: Survives application restarts
- **Reset**: Can be safely deleted; Load!64 will recreate with default values

## Parameters

| Name                  | Type     | Required | Default | Notes                                                                 |
|-----------------------|----------|----------|---------|-----------------------------------------------------------------------|
| last_game_id          | integer  | no       | none    | GameBase id of the last successfully launched game. Used to restore focus in the library view. |
| last_window_width     | integer  | no       | none    | Last window width in pixels. Used to restore window dimensions on startup. |
| last_window_height    | integer  | no       | none    | Last window height in pixels. Used to restore window dimensions on startup. |

## Behavior

### Last Game ID

When a game is successfully launched, Load!64 records its GameBase id in `last_game_id`. On the next application start, the library view scrolls to and highlights this game, providing visual continuity.

If the game no longer exists (removed from library or game directory deleted), Load!64 falls back to the first game in the library.

### Window Dimensions

Load!64 captures window dimensions when the user resizes the application window. On subsequent launches, the window opens at these dimensions.

If saved dimensions exceed the current screen resolution (e.g., moved to smaller monitor), Load!64 constrains the window to fit the available screen space.

## Example

```toml
last_game_id = 12345
last_window_width = 1280
last_window_height = 800
```

## State vs Configuration

| Aspect          | State                                      | Configuration                               |
|-----------------|--------------------------------------------|---------------------------------------------|
| **Purpose**     | Records runtime application state          | Defines application behavior                |
| **Changes**     | Automatically by application               | Manually by user                            |
| **Frequency**   | Changes frequently during use              | Changes rarely                              |
| **Loss Impact** | Cosmetic (position/size preferences lost)  | Functional (application may not work)       |
| **Examples**    | Last game, window size                     | VICE paths, log level, profiles            |

## Manual Editing

While the state file can be manually edited, this is rarely necessary:

- **Reset state**: Delete the file and restart Load!64
- **Change last game**: Modify `last_game_id` to a valid GameBase id
- **Change window size**: Modify width/height, or simply resize the window and let Load!64 update the file

Load!64 validates state values on startup. Invalid values are ignored and replaced with defaults.

## Future State

The state file is designed to accommodate additional runtime state as Load!64 evolves. Potential future additions include:

- Selected filter/sort preferences in library view
- Last active profile or controller configuration
- UI panel expansion/collapse states
- Recently launched games history

The file format is forward-compatible; older versions of Load!64 ignore unknown fields.
