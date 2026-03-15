## Primary Purpose

View and manage environment variables for a controller family, controller device, profile, or launch configuration.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> Environment Variables                              [Add]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > SDL_JOYSTICK_BLACKLIST_DEVICES   0xAAAA/0xBBBB   —                   │  │
│  │   SDL_JOYSTICK_MFI                 0               Family: Logitech    │  │
│  │   SDL_JOYSTICK_ALLOW_BACKGROUND    1               Profile: Default    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no environment variables have been set:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> Environment Variables                                        [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Select Add to add an environment variable.                                  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no environment variables exist, [Delete] is not shown.

### TOP BAR

**Focusable:** [Add] and [Delete] CTAs only<br/>
**Interactive:** [Add] and [Delete] CTAs only<br/>
**Purpose:** Display the owner name and provide actions to add and delete environment variables<br/>

`<Owner>` is the name of the controller family, controller device, profile, or launch configuration that owns these variables.

[Delete] is not shown when the list is empty. [Delete] is disabled when the focused row is inherited from a parent owner.

### [Add] CTA

Navigates to the [Environment Variable Edit screen](Environment-Variable-Edit-Screen) with empty fields.

### [Delete] CTA

Disabled when the focused row is inherited from a parent owner. When active, opens a confirmation overlay before deleting the focused environment variable.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete <Variable Name>?      │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                              |
|--------|------------------------------------------------------------------------|
| Yes    | Delete the variable and return focus to the list                       |
| No     | Close the overlay and return focus to the list                         |

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by variable name<br/>
**Purpose:** View and select environment variables for editing<br/>

Each row shows:
- Variable name (e.g. `SDL_JOYSTICK_MFI`)
- Variable value (e.g. `0`) — shown as `—` if empty
- Source: `—` if defined on the current owner, or the owner type and name if inherited (e.g. `Family: Logitech`, `Profile: Default`, `Controller: Logitech Dual Action`)

Long names and values are truncated to fit the available column width.

Selecting a row that is owned by the current owner navigates to the [Environment Variable Edit screen](Environment-Variable-Edit-Screen) pre-populated with its name and value.

Selecting an inherited row navigates to the [Environment Variable Edit screen](Environment-Variable-Edit-Screen) pre-populated with the parent's values. Saving creates a new variable on the current owner, overriding the inherited value.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display contextual hints and confirmation messages<br/>

When an inherited row is focused:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Inherited from <Type>: <Name>. Select to create a local override.           │
└──────────────────────────────────────────────────────────────────────────────┘
```

After saving a variable:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Variable Name> saved                                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

After deleting a variable:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Variable Name> deleted                                                     │
└──────────────────────────────────────────────────────────────────────────────┘
```
