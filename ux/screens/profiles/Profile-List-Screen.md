## Primary Purpose

Manage reusable launch configuration profiles.

## Secondary Purpose

- Navigate to a profile to manage its settings
- Rename or delete a profile
- Set the default profile

The Profiles screen is reached from the Admin Hub. Profiles are reusable launch configurations (autosave schedules, controller mappings, key mappings, environment variables, and VICE arguments) that can be applied to one or more games. At most one profile may be marked as the default. The default profile is automatically applied to any game whose launch configuration does not explicitly reference any profiles.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Profiles                          [Add]  [Set Default]  [Rename]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Default                                                   (default)  │  │
│  │   Multiplayer                                                          │  │
│  │   Shmups                                                               │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no profiles exist:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Profiles                                                             [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Select Add to create a profile.                                             │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no profiles exist, [Set Default], [Rename], and [Delete] are not shown as there is nothing to act on.

### TOP BAR

**Focusable:** [Add], [Set Default], [Rename], and [Delete] CTAs only<br/>
**Interactive:** [Add], [Set Default], [Rename], and [Delete] CTAs only<br/>
**Purpose:** Identify the current screen and provide access to add, rename, delete, and set the default profile<br/>

[Set Default], [Rename], and [Delete] are not shown when no profiles exist. [Set Default] is disabled when the focused profile is already the default.

### [Add] CTA

Navigates to the [Edit Profile screen](Edit-Profile-Screen) with an empty input.

### [Set Default] CTA

Marks the currently focused profile as the default. If another profile was previously the default, it is unset. Takes effect immediately with no confirmation step.

### [Rename] CTA

Navigates to the [Edit Profile screen](Edit-Profile-Screen) pre-populated with the current profile name.

### [Delete] CTA

Opens the Delete confirmation for the currently focused profile.

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by profile name<br/>
**Purpose:** Browse and select profiles<br/>

Each row shows:
- Profile name
- `(default)` label if the profile is the default

Selecting an entry navigates to the Profile Detail screen.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after creating, renaming, deleting, or changing the default profile<br/>

After creating a profile:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Profile Name> created                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```

After renaming a profile:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Old Profile Name> renamed to <New Profile Name>                            │
└──────────────────────────────────────────────────────────────────────────────┘
```

After deleting a profile:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Profile Name> deleted                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```

After setting the default:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Profile Name> set as default                                               │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Delete Confirmation

Opens when [Delete] is activated for the focused profile.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete <Profile Name>?       │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

If the profile is referenced by one or more games, a warning is shown:

```
<Profile Name> is used by <n> game(s). Deleting it will remove their profile reference.
```

| Option | Behaviour                                                                    |
|--------|------------------------------------------------------------------------------|
| Yes    | Delete the profile and return focus to the nearest remaining profile         |
| No     | Close the overlay and return focus to the list                               |
