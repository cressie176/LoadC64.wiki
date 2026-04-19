## Primary Purpose

Configure application-level settings for LoadC64.

## Secondary Purpose

- Set the games directory path
- Configure the LoadC64 Catalogue URL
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
│  │                     ┌─────────────────────────────────────┐            │  │
│  │  Games Directory *  │ /Users/steve/Games/C64_             │  [Browse]  │  │
│  │                     └─────────────────────────────────────┘            │  │
│  │                                                                        │  │
│  │                     ┌───────────────────────────────────────────────┐  │  │
│  │  Catalogue URL      │ https://github.com/LoadC64/catalogue/rel…_     │  │  │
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
│  │                     ┌─────────────────────────────────────┐            │  │
│  │  Games Directory *  │ _                                   │  [Browse]  │  │
│  │                     └─────────────────────────────────────┘            │  │
│  │                                                                        │  │
│  │                     ┌───────────────────────────────────────────────┐  │  │
│  │  Catalogue URL      │ _                                             │  │  │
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

When no catalogue URL is configured:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Catalogue features are disabled. Enter a Catalogue URL to enable them.      │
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

Fields are pre-populated with current values when already configured. Games Directory defaults to `~/Documents/LoadC64/games` if not yet configured.

### Games Directory

Path to the directory where LoadC64 looks for games. Can be typed directly or selected via the OS file picker opened by [Browse]. A valid games directory is required for LoadC64 to function.

### Catalogue URL

URL of the LoadC64 Catalogue ZIP. Leaving this field empty disables catalogue features (ROMSet lookup, metadata seeding, suggested third-party catalogue IDs).

### Show Splashscreen

Toggle controlling whether the LoadC64 splash screen is shown at startup. Pressing confirm toggles between `[On]` and `[Off]`.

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

When the Catalogue URL field is empty (and games directory is configured):

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Catalogue features are disabled. Enter a Catalogue URL to enable them.      │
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
| Catalogue URL     | String  | No       | If provided, must be a valid URL.                                            |
| Show Splashscreen | Boolean | Yes      | Defaults to on.                                                              |
