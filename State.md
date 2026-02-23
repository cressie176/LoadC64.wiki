## 1. Overview
```
state/
└── state.toml
```

**Required**: Yes<br/>
**Auto-generated**: Yes (on first launch)<br/>

Captures transient application data that changes during runtime but should persist across sessions. Unlike configuration files which define how the application should behave, the state file records what the application was doing when it last closed.

## 2. Parameters

### 2.1 Application State

| Name                  | Type     | Required | Default | Notes                                                                 |
|-----------------------|----------|----------|---------|-----------------------------------------------------------------------|
| last_game_id          | integer  | no       | none    | GameBase id of the last successfully launched game. Used to restore focus in the library view. |
| last_window_width     | integer  | no       | none    | Last window width in pixels. Used to restore window dimensions on startup. |
| last_window_height    | integer  | no       | none    | Last window height in pixels. Used to restore window dimensions on startup. |

### 2.2 Game Statistics

Per-game statistics are stored in a `[games.<game_id>]` table section, where `<game_id>` is the GameBase integer identifier.

| Name                  | Type     | Required | Default | Notes                                                                 |
|-----------------------|----------|----------|---------|-----------------------------------------------------------------------|
| last_played           | datetime | no       | none    | ISO 8601 timestamp of when the game was last launched. Displayed on Launch Game screen. |
| play_count            | integer  | no       | 0       | Number of times the game has been launched. Incremented on each launch. |
| total_time_seconds    | integer  | no       | 0       | Total play time in seconds. Updated when VICE exits. |
| last_launch_method    | string   | no       | none    | How the game was last launched. Valid values: "rom", "quickstart", "autosave", "manual_save". |

## 3. Example

```toml
# Application state
last_game_id = 12345
last_window_width = 1280
last_window_height = 800

# Per-game statistics
[games.12345]
last_played = 2026-02-12T19:30:00Z
play_count = 37
total_time_seconds = 51720  # 14h 22m
last_launch_method = "quickstart"

[games.67890]
last_played = 2026-02-20T14:15:00Z
play_count = 5
total_time_seconds = 7200  # 2h
last_launch_method = "rom"
```
