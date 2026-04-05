## 1. Overview
```
                                       ┌───────────────────────────────┐
                                       │                               │
                                       │             Game              │
                                       │                               │
                                       └───────────────────────────────┘
                                                      ┼
                                                      │
                                                      │                                             ┌──────────────────────────────────────┐
                                                      │                                            ╱│                                      │
                                                      ┼                            ┌──────────────○─│              KeyMapping              │
┌──────────────────────────┐               ┌───────────────────────┐               │               ╲│                                      │
│                          │╲              │                       │               │                └──────────────────────────────────────┘
│   EnvironmentVariable    │─○───────────○┼│  LaunchConfiguration  │┼○─────────────┘
│                          │╱              │                       │                               ┌───────────────────────────────────────┐
└──────────────────────────┘               ├───────────────────────┤                              ╱│                                       │
                                           │                       │┼────────────────────────────○─│         AutosaveConfiguration         │
                                           │ id: integer [pk]      │                              ╲│                                       │
                                           │ game_id: integer [fk] │                               └───────────────────────────────────────┘
                                           │                       │┼○─────────────┐
                                           └───────────────────────┘               │               ┌───────────────────────────────────────┐
                                                ╲│╱    ┼     ┼                     │              ╱│                                       │
                                                 ○     ○     ○                     └─────────────○─│           AutosaveSchedule            │
                                                 │     │     │                                    ╲│                                       │
                               ┌─────────────────┘     │     └──────────────────┐                  └───────────────────────────────────────┘
                               │                       │                        │
                               ○                       │                        ○
                              ╱│╲                      │                       ╱│╲
            ┌────────────────────────────────────┐     │     ┌────────────────────────────────────┐
            │                                    │     │     │                                    │
            │             Controller             │     │     │            ViceArgument            │
            │                                    │     │     │                                    │
            └────────────────────────────────────┘     │     └────────────────────────────────────┘
                                                       │
                                                       ○
                                                      ╱│╲
                                      ┌───────────────────────────────┐
                                      │                               │
                                      │            Profile            │
                                      │                               │
                                      └───────────────────────────────┘
```

A launch configuration defines the emulator settings for a specific game — the controllers assigned to it, VICE arguments, autosave schedules, key mappings, and environment variables. Each game has exactly one launch configuration.

Settings can be defined directly on the launch configuration or inherited from one or more [profiles](Profiles). Profiles are applied in order; later profiles override earlier ones where conflicts occur. Settings defined directly on the launch configuration take precedence over all profiles.

When `inherit_default_profile` is `true` (the default), the default profile is automatically applied first, before any explicitly assigned profiles. When `false`, the default profile is not applied automatically; the user may still include it explicitly in the profile list, in which case it applies at the position it appears.

## 2. Tables

### LaunchConfiguration

| Field                   | Type    | PK  | FK      | Nullable | Unique | Description                                                                                 |
|-------------------------|---------|-----|---------|----------|--------|---------------------------------------------------------------------------------------------|
| id                      | integer | yes |         |          |        | Surrogate primary key.                                                                      |
| game_id                 | integer |     | Game.id |          |        | The game this configuration is for.                                                         |
| inherit_default_profile | boolean |     |         |          |        | When true (the default), the default profile is applied automatically before any assigned profiles. When false, it is not applied unless explicitly included in the profile list. |

## 3. Example

**launch_configuration**

| id | game_id | inherit_default_profile |
|----|---------|-------------------------|
| 1  | 2       | true                    |
