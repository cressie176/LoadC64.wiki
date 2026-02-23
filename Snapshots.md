# Snapshots

Load!64 uses VICE snapshot files to save and restore game state, enabling features like quickstart, autosave, and manual save/restore.

## Location

```
snapshots/
├── autosave-<frequency>-<index>.vsf
├── autosave-<frequency>-<index>.vsf
├── quickstart.vsf
└── snapshot.vsf
```

**Directory**: `<data-dir>/games/<game-slug>--<id>/snapshots/`<br/>
**Format**: VICE Snapshot Format (`.vsf`)<br/>
**Required**: No<br/>

## What are Snapshots?

VICE snapshots are save state files that capture the complete state of the emulated system at a specific moment, including:
- CPU registers and flags
- Memory contents (RAM, ROM)
- VIC-II state (graphics chip)
- SID state (sound chip)
- CIA state (timer/IO chips)
- Drive state (disk drive mechanics and buffers)

When a snapshot is loaded, the emulator restores this exact state, allowing the game to resume from that precise moment.

## Snapshot Types

### Autosave Snapshots

**Filename pattern**: `autosave-<frequency>-<index>.vsf`<br/>
**Purpose**: Automatic rolling backups created at regular intervals during gameplay<br/>
**Management**: Automatically created and rotated by Load!64<br/>

Load!64 can be configured to automatically create rolling autosave snapshots at regular intervals. Each autosave schedule defines a frequency and retention period:

- **Frequency**: How often to create snapshots. See [Duration Formats](Duration-Formats) for supported formats.
- **Retention**: Total history window to retain. See [Duration Formats](Duration-Formats) for supported formats.
- **Rotation**: When retention is exceeded, the oldest snapshot in that schedule is deleted.

Autosave schedules can be defined in both [profiles](Configuration#3-profiles) and game-specific [launch.toml](Configuration#42-launch-configuration-file) files. When multiple sources define autosaves, they are merged together. Each schedule can be individually enabled or disabled using the `enabled` flag (defaults to `true` if omitted).

**Example configuration**:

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

### Quickstart Snapshot

**Filename**: `quickstart.vsf`<br/>
**Purpose**: Bypasses loading screens and intro sequences<br/>
**Management**: Manually created by user<br/>

`quickstart.vsf` is an optional snapshot intended to start the game in a ready-to-play state, typically at:
- The title screen
- The main menu
- The beginning of gameplay
- After character selection

If present, Load!64 offers "Quickstart" as a launch option, allowing users to bypass long loading sequences, cracktros, or unskippable intros.

**Behavior**:
- Only one `quickstart.vsf` per game
- Manually created by user (via VICE or Load!64 UI)
- Not automatically overwritten or rotated
- Optional - if absent, quickstart option is not shown

**Use cases**:
- Games with long loading times (multi-load titles)
- Games with unskippable intro sequences
- Games that require initial setup (difficulty selection, naming character)

### Manual Snapshot

**Filename**: `snapshot.vsf`<br/>
**Purpose**: User-created save point<br/>
**Management**: Manually created and managed by user<br/>

`snapshot.vsf` represents a user-created snapshot saved from within VICE or via the Load!64 UI.

**Behavior**:
- No special behavior or meaning
- Not rotated or automatically overwritten
- Can be overwritten manually by user
- Additional custom `.vsf` files can be created with any filename
- All `.vsf` files in the snapshots directory are selectable in the Load!64 UI

**Use cases**:
- Save before difficult sections
- Preserve high scores or achievements
- Create multiple save points with different filenames
- Backup progress before experimentation

## Creating Snapshots

### Via VICE

While a game is running in VICE, snapshots can be created using VICE's built-in commands:
- Menu: `File > Save snapshot`
- Keyboard shortcut: varies by platform

Save the snapshot file to the game's `snapshots/` directory with the appropriate filename.

### Via Load!64 UI

Load!64 provides UI controls to create snapshots during gameplay:
- Autosave snapshots are created automatically when enabled
- Quickstart and manual snapshots can be saved via the Load!64 control panel

Refer to the Load!64 user interface documentation for specific controls.

## Loading Snapshots

When launching a game, Load!64 presents available snapshots:
- **Quickstart** (if `quickstart.vsf` exists)
- **Last autosave** (most recent autosave across all schedules)
- **Manual snapshots** (user-created `.vsf` files)

Users can also browse all available snapshots and select a specific one to load.

## Snapshot Management

### Autosave Rotation

Autosave snapshots are automatically managed:
1. When frequency timer expires, create new snapshot with incremented index
2. If retention limit exceeded, delete oldest snapshot for that frequency
3. Each frequency schedule maintains its own index counter and rotation

**Example**: With `frequency = "10s"` and `retention = "1m"`:
- Save every 10 seconds
- Keep 6 snapshots (60s ÷ 10s = 6)
- After 6 saves, delete `autosave-10s-0.vsf` and create `autosave-10s-6.vsf`

### Manual Cleanup

Users can manually delete snapshots from the `snapshots/` directory:
- Autosave snapshots can be deleted without affecting autosave configuration
- Deleting `quickstart.vsf` removes the quickstart option until recreated
- Deleting `snapshot.vsf` removes that manual save point

Load!64 will not recreate manually-deleted snapshots except through autosave schedules.

## Best Practices

### Autosave Configuration

**Short-term safety net**:
```toml
[[autosaves]]
frequency = "30s"
retention = "5m"
```
Protects against recent mistakes (10 snapshots over 5 minutes).

**Long-term checkpoints**:
```toml
[[autosaves]]
frequency = "10m"
retention = "2h"
```
Provides deeper history for reverting major decisions (12 snapshots over 2 hours).

**Combined approach**:
```toml
[[autosaves]]
frequency = "30s"
retention = "5m"

[[autosaves]]
frequency = "10m"
retention = "2h"
```
Both frequent saves for immediate undo and longer-term checkpoints.

### Quickstart Creation

Create quickstart snapshots at the best entry point:
- **After** initial loading/setup
- **Before** time-sensitive gameplay begins
- **At** a neutral moment (title screen, pause menu)

Avoid creating quickstart snapshots:
- Mid-action or during gameplay
- During cutscenes or dialogues
- Before required configuration screens

### Storage Considerations

Snapshot files are typically 50-200 KB each. Aggressive autosave schedules can accumulate many files:
- `frequency = "10s"`, `retention = "1h"` = 360 snapshots = ~18-72 MB
- Monitor disk usage for games with multiple autosave schedules
- Disable autosave schedules if storage is constrained

## Compatibility

### VICE Version Compatibility

Snapshots are tied to specific VICE versions. A snapshot created with VICE 3.7 may not load correctly in VICE 3.8 or vice versa.

**Recommendations**:
- Recreate quickstart snapshots after VICE upgrades
- Autosave snapshots will naturally refresh as you play
- Manual snapshots may become incompatible after VICE updates

### Cross-Platform Compatibility

VICE snapshots are generally portable across platforms (macOS, Windows, Linux), provided:
- The same VICE version is used
- The same ROM files are available
- File paths are adjusted for platform differences

## Troubleshooting

### Snapshot Fails to Load

**Possible causes**:
- Snapshot created with different VICE version
- ROM files have changed or are missing
- Snapshot file is corrupted

**Resolution**:
- Delete incompatible snapshot and create a new one
- Verify ROM files match those used when snapshot was created
- Check file integrity (re-copy from backup if available)

### Autosave Not Creating Snapshots

**Possible causes**:
- Autosave schedule is disabled (`enabled = false`)
- Game is not running (VICE must be active)
- Snapshots directory is not writable

**Resolution**:
- Check autosave configuration in `launch.toml` or profiles
- Verify game is launched and running in VICE
- Check filesystem permissions on snapshots directory

### Too Many Autosave Files

**Possible causes**:
- Retention period is too long
- Multiple autosave schedules are active
- Index counter is incrementing without rotation

**Resolution**:
- Reduce retention period in configuration
- Disable unnecessary autosave schedules
- Manually delete old autosave files if needed
