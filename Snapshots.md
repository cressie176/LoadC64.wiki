## 1. Overview
```
games/
└── <game-slug>--<id>/
    └── snapshots/
        ├── autosave-<frequency>-<index>.vsf
        ├── autosave-<frequency>-<index>.png
        ├── quickstart.vsf
        ├── quickstart.png
        ├── <user-defined>.vsf
        └── <user-defined>.png
```

**Required**: No<br/>
**Auto-generated**: Yes (for autosave snapshots and their screenshots)<br/>

VICE snapshot files (`.vsf` format) that save and restore game state, enabling features like quickstart, autosave, and manual save/restore. When snapshots are taken with Load!64, a screenshot (`.png`) is automatically captured alongside each snapshot file for visual identification in the UI.

## 2. Autosave Snapshots

**Filename pattern**: `autosave-<frequency>-<index>.vsf`<br/>
**Purpose**: Automatic rolling backups created at regular intervals during gameplay<br/>
**Management**: Automatically created and rotated by Load!64<br/>

Load!64 can be configured to automatically create rolling autosave snapshots at regular intervals. Each autosave schedule defines a frequency and retention period:

- **Frequency**: How often to create snapshots. See [Duration Formats](Duration-Formats) for supported formats.
- **Retention**: Total history window to retain. See [Duration Formats](Duration-Formats) for supported formats.
- **Rotation**: When retention is exceeded, the oldest snapshot in that schedule is deleted.

Autosave schedules can be defined in both [profiles](Profiles) and game-specific [launch.toml](Games#launch-configuration-file) files. When multiple sources define autosaves, they are merged together. Each schedule can be individually enabled or disabled using the `enabled` flag (defaults to `true` if omitted).

### 2.1 Example

```toml
[[autosaves]]
frequency = "10s"
retention = "1m"

[[autosaves]]
frequency = "5m"
retention = "1h"
enabled = false
```

This configuration creates two autosave schedules:
1. High-frequency: Save every 10 seconds, keep 1 minute of history (6 snapshots)
2. Low-frequency: Save every 5 minutes, keep 1 hour of history (12 snapshots) - currently disabled

**Filename examples**:
- `autosave-10s-0.vsf`
- `autosave-10s-1.vsf`
- `autosave-5m-0.vsf`

The index increments with each new save within that frequency schedule.

### 3. Quickstart Snapshot

**Filename**: `quickstart.vsf`<br/>
**Purpose**: Bypasses loading screens and intro sequences<br/>
**Management**: Manually created by user<br/>

If present, Load!64 offers "Quickstart" as a launch option, allowing users to bypass long loading sequences, cracktros, or unskippable intros.

**Behavior**:
- Only one `quickstart.vsf` per game
- Manually created by user (via VICE or Load!64 UI)
- Not automatically overwritten or rotated
- Optional - if absent, quickstart option is not shown

### 4. Manual Snapshot

**Filename**: `<user-defined>.vsf`<br/>
**Purpose**: User-created save point<br/>
**Management**: Manually created and managed by user<br/>

