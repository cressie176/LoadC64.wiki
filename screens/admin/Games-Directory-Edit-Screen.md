## Primary Purpose

Set the path to the directory where Load!64 looks for games.

## Secondary Purpose

- Create the directory if it does not yet exist

A valid games directory is required for Load!64 to function. The user cannot leave this screen without a valid path configured. [Cancel] is only available when a valid path is already saved.

## Main Screen Design

When a path is already configured:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Games Directory                                                             │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │   Path            │ /Users/steve/Games/C64_                         │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │   [Save]   [Cancel]                                                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no path is configured (first run or unconfigured):

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Games Directory                                                             │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │   Path            │ _                                               │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │   [Save]                                                               │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  A games directory is required to continue.                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the current screen<br/>

### FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Enter or edit the path to the games directory<br/>

Pre-populated with the current path if configured. If not yet configured, defaults to `~/Documents/Load64/games`.

### [Save] / [Cancel]

- [Save] validates the path. If the path exists, saves it, triggers an audit of the games directory, and returns to the [General Settings screen](General-Settings-Screen). If the path does not exist, opens the Create Directory confirmation overlay. If the path is otherwise invalid, displays an error in the bottom bar and keeps the form open.
- [Cancel] discards changes and returns to the [General Settings screen](General-Settings-Screen). [Cancel] is only shown when a valid games directory is already configured.

### Create Directory Confirmation

Shown when [Save] is activated and the entered path does not exist.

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

| Option | Behaviour                                                                               |
|--------|-----------------------------------------------------------------------------------------|
| Yes    | Create the directory, save the path, trigger an audit, and return to General Settings   |
| No     | Close the overlay and return to the form                                                |

If the directory cannot be created (e.g. insufficient permissions), an error is shown in the bottom bar and the form remains open.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display status messages and validation errors<br/>

When no path is configured:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  A games directory is required to continue.                                  │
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

| Name | Type   | Required | Notes                                                                    |
|------|--------|----------|--------------------------------------------------------------------------|
| Path | String | Yes      | Must not be empty. Must be an existing directory or one that can be created. |
