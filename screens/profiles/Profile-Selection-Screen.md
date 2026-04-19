## Primary Purpose

Assign and order the profiles that apply to this game's launch configuration.

## Main Screen Design

With profiles assigned:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Profiles                                      [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │                                                                             │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > 1   Fast Load                                                        │  │
│  │   2   Multiplayer                                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [x] Inherit from default profile                                            │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

With no profiles assigned:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Profiles                                      [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  [x] Inherit from default profile                                            │
│                                                                              │
│  Select Add to assign a profile to this game.                                │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Add] and [Back] CTAs only<br/>
**Interactive:** [Add] and [Back] CTAs only<br/>
**Purpose:** Display the game name and provide access to add profiles<br/>

[Add] is disabled when all profiles have already been assigned.

### INHERIT FROM DEFAULT PROFILE

**Focusable:** Yes<br/>
**Interactive:** Yes<br/>
**Purpose:** Control whether the default profile is automatically applied before any assigned profiles<br/>

Always visible. Reflects the current value of `inherit_default_profile` on the launch configuration. When checked, the default profile is applied automatically before any profiles in the list. When unchecked, the default profile is not applied automatically; it may still be added explicitly via [Add], in which case it applies at its position in the list.

### [Add] CTA

Disabled when all profiles have already been assigned. When active, opens the Profile Selection overlay showing all profiles not already assigned to this game in alphabetical order. Selecting a profile appends it to the end of the list.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Profiles                                      [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                    ┌──────────────────────────────┐                          │
│                    │ > Adventure                  │                          │
│                    │   Multiplayer                │                          │
│                    └──────────────────────────────┘                          │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When [Add] is focused but disabled (all profiles assigned):

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  All profiles are already assigned.                                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

### [Back] CTA

Returns to the previous screen.

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** No<br/>
**Order:** User-defined; determines the order profiles are applied<br/>
**Purpose:** View and reorder the profiles assigned to this game<br/>

Each row shows:
- Position number
- Profile name

Profiles are applied in order — later profiles override earlier ones where conflicts occur. When `inherit_default_profile` is `true`, the default profile is applied first, ahead of any profiles in this list.

### Context Menu

| Action  | Behaviour                                                                   |
|---------|-----------------------------------------------------------------------------|
| Reorder | Enters reorder mode for the focused profile. See [Reorder Mode](User-Experience#reorder-mode). |
| Remove  | Removes the focused profile from the list immediately. No confirmation required. |

## Navigation

**Focus regions and Tab order:** LIST → Inherit from default profile → TOP BAR → LIST

| Region                        | Entry focus            |
|-------------------------------|------------------------|
| LIST                          | first assigned profile |
| Inherit from default profile  | the checkbox           |
| TOP BAR                       | leftmost CTA           |

When no profiles are assigned, LIST is skipped in the Tab order: Inherit from default profile → TOP BAR → Inherit from default profile.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display contextual hints and confirmation messages<br/>

After adding a profile:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Profile Name> added                                                        │
└──────────────────────────────────────────────────────────────────────────────┘
```

After removing a profile:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Profile Name> removed                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```
