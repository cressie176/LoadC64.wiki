## Primary Purpose

Assign and order the profiles that apply to this game's launch configuration.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Profiles            [Add]  [Move Up]  [Move Down]  [Remove]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > 1   Default                                                          │  │
│  │   2   Fast Load                                                        │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no profiles have been assigned:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Profiles            [Add]  [Move Up]  [Move Down]  [Remove]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Select Add to assign a profile to this game.                                │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Add], [Move Up], [Move Down], and [Remove] CTAs only<br/>
**Interactive:** [Add], [Move Up], [Move Down], and [Remove] CTAs only<br/>
**Purpose:** Display the game name and provide actions to manage profile assignments<br/>

[Add] is disabled when all profiles have already been assigned. [Remove] is disabled when no profiles are assigned. [Move Up] is disabled when the first profile is focused. [Move Down] is disabled when the last profile is focused.

### [Add] CTA

Disabled when all profiles have already been assigned. When active, opens the Profile Selection overlay showing all profiles not already assigned to this game in alphabetical order. Selecting a profile appends it to the end of the list.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Profiles            [Add]  [Move Up]  [Move Down]  [Remove]  │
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

### [Move Up] CTA

Moves the focused profile one position up in the list. Disabled when the first profile is focused.

### [Move Down] CTA

Moves the focused profile one position down in the list. Disabled when the last profile is focused.

### [Remove] CTA

Disabled when no profiles are assigned. When active, removes the focused profile from the list immediately. No confirmation is required.

When [Remove] is focused but disabled (no profiles assigned):

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  No profiles assigned.                                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** No<br/>
**Order:** User-defined; determines the order profiles are applied<br/>
**Purpose:** View and reorder the profiles assigned to this game<br/>

Each row shows:
- Position number
- Profile name

Profiles are applied in order — later profiles override earlier ones where conflicts occur. If no profiles are assigned, the default profile is automatically applied if one exists. If no profiles are assigned and no default profile exists, the game launches with no profile applied.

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
