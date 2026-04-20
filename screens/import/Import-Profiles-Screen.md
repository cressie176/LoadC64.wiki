## Primary Purpose

Review the default profile inheritance setting and optionally assign additional profiles to the game's launch configuration during import.

## Main Screen Design

With profiles assigned:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Profiles                    [Add]  [Next]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Profiles are applied in order. Use Reorder to change the sequence.          │
│                                                                              │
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
│  Import Games > <Title> > Profiles                    [Add]  [Next]  [Back]  │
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

**Focusable:** [Add], [Next], and [Back] CTAs only<br/>
**Interactive:** [Add], [Next], and [Back] CTAs only<br/>
**Purpose:** Show the game being imported and provide profile management and progression actions<br/>

The title displays `Import Games > <Title> > Profiles`. See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

### [Add] CTA

Disabled when all profiles have already been assigned. When active, opens the Profile Selection overlay showing all profiles not already assigned to this game in alphabetical order. Selecting a profile appends it to the end of the list.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Profiles                    [Add]  [Next]  [Back]  │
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

### [Next] CTA

Navigates to the [Import Compilations screen](Import-Compilations-Screen).

### [Back] CTA

Returns to the previous screen.

### INHERIT FROM DEFAULT PROFILE

**Focusable:** Yes<br/>
**Interactive:** Yes<br/>
**Purpose:** Control whether the default profile is automatically applied before any assigned profiles<br/>

Always visible. Reflects the current value of `inherit_default_profile` on the launch configuration. When checked, the default profile is applied automatically before any profiles in the list. When unchecked, the default profile is not applied automatically; it may still be added explicitly via [Add], in which case it applies at its position in the list.

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** No<br/>
**Order:** User-defined; determines the order profiles are applied<br/>
**Purpose:** View and reorder the profiles explicitly assigned to this game<br/>

Each row shows:
- Position number
- Profile name

Profiles are applied in order — later profiles override earlier ones where conflicts occur. When `inherit_default_profile` is `true`, the default profile is applied first, ahead of any profiles in this list.

### Context Menu

| Action  | Behaviour                                                                      |
|---------|--------------------------------------------------------------------------------|
| Reorder | Enters reorder mode for the focused profile. See [Reorder Mode](User-Experience#reorder-mode). |
| Remove  | Removes the focused profile from the list immediately. No confirmation required. |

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

### Behaviour

- Escape returns to the [Import Controls screen](Import-Controls-Screen) without discarding any choices.
- When no profiles have been assigned, the empty state message is shown instead of the list.
