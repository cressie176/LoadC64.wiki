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

## Example

```toml
last_game_id = 12345
last_window_width = 1280
last_window_height = 800
```
