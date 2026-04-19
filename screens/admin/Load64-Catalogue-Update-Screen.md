## Primary Purpose

Download and import the latest Load!64 Catalogue from the configured Catalogue URL.

## Secondary Purpose

- Show the current catalogue version and import timestamp
- Report success or failure of the update

The Load!64 Catalogue Update screen is reached from the [Admin Hub](Admin-Hub-Screen). It is not available when no Catalogue URL is configured in [General Settings](General-Settings-Screen).

## Main Screen Design

Before update is triggered:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Update Load!64 Catalogue                                  [Update]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  DETAILS                                                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  Catalogue URL   https://github.com/LoadC64/catalogue/rel…              │  │
│  │  Version         1.4.2                                                 │  │
│  │  Last updated    14 Mar 2026 at 09:22                                  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

While the update is in progress:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Update Load!64 Catalogue                                            [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  DETAILS                                                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  Catalogue URL   https://github.com/LoadC64/catalogue/rel…              │  │
│  │  Version         1.4.2                                                 │  │
│  │  Last updated    14 Mar 2026 at 09:22                                  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Updating catalogue…                                                         │
└──────────────────────────────────────────────────────────────────────────────┘
```

After a successful update:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Update Load!64 Catalogue                                  [Update]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  DETAILS                                                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  Catalogue URL   https://github.com/LoadC64/catalogue/rel…              │  │
│  │  Version         1.5.0                                                 │  │
│  │  Last updated    6 Apr 2026 at 14:05                                   │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Catalogue updated successfully.                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

After a failed update:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Update failed: <error message>                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no Catalogue URL is configured:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Update Load!64 Catalogue                                            [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  DETAILS                                                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  Catalogue URL   Not configured                                        │  │
│  │  Version         —                                                     │  │
│  │  Last updated    Never                                                 │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Catalogue features are disabled. Enter a Catalogue URL to enable them.      │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Update] and [Back] CTAs only<br/>
**Interactive:** [Update] and [Back] CTAs only<br/>
**Purpose:** Identify the current screen and initiate the catalogue update<br/>

[Update] is shown only when a Catalogue URL is configured and no update is currently in progress.

### [Update] CTA

Initiates the catalogue update. Hidden while an update is in progress. On activation:

1. Downloads the ZIP from the configured Catalogue URL
2. Expands the archive
3. Parses each game file and imports the data into the local catalogue database
4. Replaces any previously imported catalogue data

### [Back] CTA

Returns to the [Admin Hub screen](Admin-Hub-Screen). When an update is in progress, [Back] is still available; navigating away does not cancel the update.

### DETAILS

**Type:** Read-only display<br/>
**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Show the current catalogue state before and after an update<br/>

| Field         | Value when configured                            | Value when not configured |
|---------------|--------------------------------------------------|---------------------------|
| Catalogue URL | Truncated URL from General Settings              | `Not configured`          |
| Version       | Version string from the last imported catalogue  | `—`                       |
| Last updated  | Date and time of the last successful import      | `Never`                   |

The Version and Last updated fields reflect the most recently imported catalogue data. They update immediately after a successful update completes.

Date and time are displayed in the user's local timezone using the format `D Mon YYYY at HH:MM`. See [User Experience](User-Experience) for date/time display rules.

The Catalogue URL is truncated with an ellipsis if it exceeds the available column width.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display update progress and outcome messages<br/>

| State                       | Message                                                                   |
|-----------------------------|---------------------------------------------------------------------------|
| No Catalogue URL configured | `Catalogue features are disabled. Enter a Catalogue URL to enable them.`  |
| Update in progress          | `Updating catalogue…`                                                     |
| Update succeeded            | `Catalogue updated successfully.`                                         |
| Update failed               | `Update failed: <error message>`                                          |
| Idle                        | (empty)                                                                   |

### Behaviour

- Escape returns to the [Admin Hub screen](Admin-Hub-Screen).
- If no Catalogue URL is configured, [Update] is not shown and the bottom bar shows the disabled message.
- Navigating away while an update is in progress does not cancel the update.
