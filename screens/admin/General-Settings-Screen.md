## Primary Purpose

Configure application-level settings for Load!64.

## Secondary Purpose

- Set the games directory path
- Configure the Load!64 Server host
- Enable or disable the splash screen

The General Settings screen is reached from the Admin Hub.

## Main Screen Design

When all settings are configured:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  General Settings                                                    [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                     ┌───────────────────────────────────────────────┐  │  │
│  │  Games Directory *  │ /Users/steve/Games/C64_                       │  │  │
│  │                     └───────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │                     ┌───────────────────────────────────────────────┐  │  │
│  │  Server             │ api.load64.app:443_                           │  │  │
│  │                     └───────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │  Show Splashscreen  [On]                                               │  │
│  │                                                                        │  │
│  │  [Save]   [Cancel]                                                     │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no games directory is configured (first run or unconfigured):

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  General Settings                                                            │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                     ┌───────────────────────────────────────────────┐  │  │
│  │  Games Directory *  │ _                                             │  │  │
│  │                     └───────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │                     ┌───────────────────────────────────────────────┐  │  │
│  │  Server             │ _                                             │  │  │
│  │                     └───────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │  Show Splashscreen  [On]                                               │  │
│  │                                                                        │  │
│  │  [Save]                                                                │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  A games directory is required to continue.                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no server host is configured:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Online features are disabled. Enter a Server host to enable them.           │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Back] CTA only (when a games directory is already configured)<br/>
**Interactive:** [Back] CTA only (when a games directory is already configured)<br/>
**Purpose:** Identify the current screen<br/>

[Back] is only shown when a valid games directory is already configured. When no games directory is configured, the top bar has no CTAs and the user cannot leave without saving a valid path.

### FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Edit all application-level settings in one place<br/>

Fields are pre-populated with current values when already configured. Games Directory defaults to `~/Documents/Load64/games` if not yet configured.

### Games Directory

Path to the directory where Load!64 looks for games. A valid games directory is required for Load!64 to function.

### Server

Host address of the Load!64 Server, including an optional port (e.g. `api.load64.app:443`). Leaving this field empty disables all online features (ROMSet lookup, metadata import, confidence tracking).

### Show Splashscreen

Toggle controlling whether the Load!64 splash screen is shown at startup. Pressing confirm toggles between `[On]` and `[Off]`.

### [Save] / [Cancel]

- [Save] validates all fields. If the games directory path exists, saves all settings and returns to the [Admin Hub screen](Admin-Hub-Screen). If the games directory path does not exist, opens the Create Directory confirmation overlay. If any field is otherwise invalid, displays an error in the bottom bar and keeps the form open.
- [Cancel] discards changes and returns to the [Admin Hub screen](Admin-Hub-Screen). [Cancel] is only shown when a valid games directory is already configured.

### Create Directory Confirmation

Shown when [Save] is activated and the entered games directory path does not exist.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Create directory?            │                          │
│                    │ <path>                       │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                                             |
|--------|---------------------------------------------------------------------------------------|
| Yes    | Create the directory, save all settings, trigger an audit, and return to Admin Hub    |
| No     | Close the overlay and return to the form                                              |

If the directory cannot be created (e.g. insufficient permissions), an error is shown in the bottom bar and the form remains open.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display status messages and validation errors<br/>

When no games directory is configured:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  A games directory is required to continue.                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

When the Server field is empty (and games directory is configured):

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Online features are disabled. Enter a Server host to enable them.           │
└──────────────────────────────────────────────────────────────────────────────┘
```

After a validation error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Error message>                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Validation Rules

| Name              | Type    | Required | Notes                                                                        |
|-------------------|---------|----------|------------------------------------------------------------------------------|
| Games Directory   | String  | Yes      | Must not be empty. Must be an existing directory or one that can be created. |
| Server            | String  | No       | If provided, must be a valid hostname and optional port.                     |
| Show Splashscreen | Boolean | Yes      | Defaults to on.                                                              |
