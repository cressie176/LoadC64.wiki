## 1. Overview
```
games/
└── <game-slug>--<id>/
    └── snapshots/
        ├── autosave-<timestamp>.vsf
        ├── autosave-<timestamp>.png
        ├── quickstart.vsf
        ├── quickstart.png
        ├── <user-defined>.vsf
        └── <user-defined>.png
```

VICE snapshot files (`.vsf` format) that save and restore game state, enabling features like quickstart, autosave, and manual save/restore. When snapshots are taken with Load!64, a screenshot (`.png`) is automatically captured alongside each snapshot file for visual identification in the UI.

## 2. Autosave Snapshots

```
            ┌───────────────────────┐                                                                
            │                       │                                                                
            │  LaunchConfiguration  │┼─────────┐                                                     
            │                       │          │                                                     
            └───────────────────────┘          │
                       ┼                       │           ┌───────────────────────────────────────┐ 
                       ○                       │          ╱│                                       │ 
                       │                       └─────────○─│         AutosaveConfiguration         │ 
                       ○                                  ╲│                                       │
                      ╱│╲                                  ├───────────────────────────────────────┤ 
┌───────────────────────────────────────────┐              │ id: integer [pk]                      │
│                                           │              │ launch_configuration_id: integer [fk] │
│             AutosaveSchedule              │┼───────────○┼│ autosave_schedule_id: integer [fk]    │
│                                           │              │ enabled: boolean                      │
├───────────────────────────────────────────┤              └───────────────────────────────────────┘
│ id: integer [pk]                          │                                  ┼                     
│ profile_id: integer [fk]                  │                                  │                     
│ launch_configuration_id: integer [fk]     │                                  ○                    
│ frequency_value: integer [required]       │                                 ╱│╲ 
│ retention: integer [required]             │              ┌──────────────────────────────────────────┐ 
└───────────────────────────────────────────┘              │                 Autosave                 │    
                     ╲│╱                                   │                                          │
                      ○                                    ├──────────────────────────────────────────┤ 
                      │                                    │ id: integer [pk]                         │
                      │                                    │ autosave_configuration_id: integer [fk]  │
                      ○                                    │ scheduled_at: timestamp [required]       │
                      ┼                                    └──────────────────────────────────────────┘
            ┌────────────────────┐
            │                    │
            │      Profile       │
            │                    │
            └────────────────────┘
```

Load!64 can be configured to automatically create rolling autosave snapshots at regular intervals during gameplay. Autosave schedules are defined in [profiles](Profiles) or game-specific launch configurations, and are merged when both define schedules. Each `AutosaveConfiguration` links a launch configuration to a schedule and can be individually enabled or disabled.

When a snapshot is due, Load!64 records an `Autosave` row with the time it was scheduled. The snapshot file path is derived at runtime from the game directory and `scheduled_at` timestamp — it is not stored in the database. If multiple schedules fire at the same time for the same game, they deduplicate to a single snapshot file since the derived path is identical.

When the number of autosaves for a schedule exceeds its retention count, Load!64 deletes the oldest. When the last `Autosave` row for a given `scheduled_at` and game is deleted, Load!64 also deletes the snapshot file and its associated screenshot from disk.

### 2.1 Tables

#### AutosaveSchedule

| Field      | Type    | PK  | FK         | Nullable | Unique | Description                                                                            |
|------------|---------|-----|------------|----------|--------|----------------------------------------------------------------------------------------|
| id         | integer | yes |            |          |        | Surrogate primary key.                                                                 |
| profile_id | integer |     | Profile.id | yes      |        | The profile this schedule belongs to.                                                  |
| frequency  | text    |     |            |          |        | How often to snapshot (e.g. `"10s"`, `"5m"`). See [Duration Formats](Duration-Formats) |
| retention  | integer |     |            |          |        | Number of autosaves to retain. When exceeded, the oldest is deleted.                   |

#### AutosaveConfiguration

| Field                   | Type    | PK  | FK                     | Nullable | Unique | Description                                          |
|-------------------------|---------|-----|------------------------|----------|--------|------------------------------------------------------|
| id                      | integer | yes |                        |          |        | Surrogate primary key.                               |
| launch_configuration_id | integer |     | LaunchConfiguration.id |          |        | The launch configuration this applies to.            |
| autosave_schedule_id    | integer |     | AutosaveSchedule.id    |          |        | The schedule driving this autosave.                  |
| enabled                 | boolean |     |                        |          |        | Whether this autosave is active. Defaults to `true`. |

#### Autosave

| Field                     | Type      | PK  | FK                       | Nullable | Unique | Description                                     |
|---------------------------|-----------|-----|--------------------------|----------|--------|-------------------------------------------------|
| id                        | integer   | yes |                          |          |        | Surrogate primary key.                          |
| autosave_configuration_id | integer   |     | AutosaveConfiguration.id |          |        | The configuration that triggered this autosave. |
| scheduled_at              | timestamp |     |                          |          |        | When this autosave was scheduled.               |

### 2.2 Example

Two schedules fire at `2025-01-01T12:00:00Z` for the same game. They deduplicate to one file.

**autosave_schedule**

| id | profile_id | frequency | retention |
|----|------------|-----------|-----------|
| 1  | 1          | 10s       | 6         |
| 2  | 1          | 5m        | 12        |

**autosave_configuration**

| id | launch_configuration_id | autosave_schedule_id | enabled |
|----|-------------------------|----------------------|---------|
| 1  | 1                       | 1                    | true    |
| 2  | 1                       | 2                    | true    |

**autosave**

| id | autosave_configuration_id | scheduled_at         |
|----|---------------------------|----------------------|
| 1  | 1                         | 2025-01-01T12:00:00Z |
| 2  | 2                         | 2025-01-01T12:00:00Z |

Both rows share the same `scheduled_at`, so Load!64 derives the same path (`games/wizball--2/snapshots/autosave-20250101120000.vsf`) for both and writes only one file.

## 3. Quickstart Snapshot

A quickstart snapshot is saved to the fixed filename `quickstart.vsf`. If present, Load!64 offers "Quickstart" as a launch option, allowing users to bypass long loading screens, cracktros, or unskippable intros.

It can be created from either:
- **Load!64 UI** — via the Quicksave feature during an active session
- **VICE directly** — using VICE's built-in snapshot save

Taking a new quickstart snapshot overwrites the existing one. To delete a quickstart snapshot, use the file system directly.

## 4. Manual Snapshots

Manual snapshots are user-defined save points created during gameplay and named by the user. They are stored alongside autosave and quickstart snapshots in the game's `snapshots/` directory.

They can be created from either:
- **Load!64 UI** — via the Snapshot feature during an active session
- **VICE directly** — using VICE's built-in snapshot save

Multiple manual snapshots can exist for a game simultaneously. To delete a manual snapshot, use the file system directly.
