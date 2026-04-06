## Primary Purpose

View and manage environment variables for a controller family, controller device, profile, or launch configuration.

## Main Screen Design

When the owner is a controller or launch configuration (can inherit from parent):

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> > Environment Variables                              [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │   Name                  Value           Source                         │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │ > SDL_JOYSTICK_BLACK…   0xAAAA/0xBBBB   —                              │  │
│  │   SDL_JOYSTICK_MFI      0               Logitech (Controller Family)   │  │
│  │   SDL_JOYSTICK_ALLOW…   1               Default (Profile)              │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When the owner is a profile (no inheritance; Source column is omitted):

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> > Environment Variables                              [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │   Name                  Value                                          │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │ > SDL_JOYSTICK_BLACK…   0xAAAA/0xBBBB                                  │  │
│  │   SDL_JOYSTICK_MFI      0                                              │  │
│  │   SDL_JOYSTICK_ALLOW…   1                                              │  │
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
│  <Owner> > Environment Variables                              [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Select Add to add an environment variable.                                  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Add] and [Back] CTAs<br/>
**Interactive:** [Add] and [Back] CTAs<br/>
**Purpose:** Display the owner name and provide access to add environment variables<br/>

`<Owner>` is the full breadcrumb path to the owner. i.e.

| Owner                | Owner Template                      | Example                                                    |
|----------------------|-------------------------------------|------------------------------------------------------------|
| Controller Families  | Controller Families > <Family Name> | Controller Families > Logitech > Environment Variables     |
| Controllers          | Controllers > <Device Name>         | Controllers > Logitech Dual Action > Environment Variables |
| Profile              | Profiles > <Profile Name>           | Profiles > Default > Environment Variables                 |
| Launch Configuration | <Game Title>                        | The Last Ninja > Environment Variables                     |

### [Add] CTA

Navigates to the [Environment Variable Edit screen](Environment-Variable-Edit-Screen) with empty fields.

### [Back] CTA

Returns to the previous screen.

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by variable name<br/>
**Purpose:** View and select environment variables for editing<br/>

Each row shows:
- Variable name (e.g. `SDL_JOYSTICK_MFI`)
- Variable value (e.g. `0`) — shown as `—` if empty
- Source (controller and launch configuration owners only): `—` if defined on the current owner, or the name and owner type if inherited (e.g. `Logitech (Family)`, `Default (Profile)`, `Logitech Dual Action (Controller)`). Omitted when the owner is a profile, as profiles have no parent to inherit from.

Selecting a row that is owned by the current owner navigates to the [Environment Variable Edit screen](Environment-Variable-Edit-Screen) pre-populated with its name and value.

Selecting an inherited row navigates to the [Environment Variable Edit screen](Environment-Variable-Edit-Screen) pre-populated with the parent's values. Saving creates a new variable on this owner, overriding the inherited value.

### Context Menu

Only available on rows owned by the current owner. Not available on inherited rows.

| Action | Behaviour                                                                  |
|--------|----------------------------------------------------------------------------|
| Delete | Opens a confirmation overlay before deleting the focused environment variable |

Delete confirmation overlay:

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

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display contextual hints and confirmation messages<br/>

When an inherited row is focused:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Inherited from <Type>: <Name>. Select to override this value.               │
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
