## Primary Purpose

Assign and order the profiles that apply to this game's launch configuration.

## Main Screen Design

With profiles available:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Profiles                                                     │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > [x] Fast Load                                                        │  │
│  │   [x] Multiplayer                                                      │  │
│  │   [ ] Adventure                                                        │  │
│  │   [x] Default Profile                                                  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [Save]  [Cancel]                                                            │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

With no profiles available:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Profiles                                                     │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > [x] Default Profile                                                  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [Save]  [Cancel]                                                            │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** No CTAs<br/>
**Interactive:** No<br/>
**Purpose:** Display the game name<br/>

The top bar contains no CTAs. [Cancel] in the form area is the sole way to leave without saving.

## LIST

**Type:** Multi-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Default Profile first, then all other profiles alphabetically<br/>
**Purpose:** Select which profiles are assigned to this game<br/>

The first row is always **Default Profile**, followed by all other profiles in alphabetical order. Each row shows:

- A checkbox indicating current pending state (`[x]` selected, `[ ]` unselected)
- Profile name

The Default Profile row reflects `inherit_default_profile` on the launch configuration. When checked, the default profile is applied automatically before any explicitly assigned profiles. When unchecked, it is not applied automatically.

Selecting any row toggles its pending state. No changes are saved until [Save] is activated.

## [Save] / [Cancel]

- [Save] updates the game's assigned profiles to match the checked state and returns to the previous screen.
- [Cancel] discards all pending changes and returns to the previous screen.

## Navigation

**Focus regions and Tab order:** LIST → [Save] / [Cancel] → LIST

| Region            | Entry focus                              |
|-------------------|------------------------------------------|
| LIST              | Default Profile (first row)              |
| [Save] / [Cancel] | [Save]                                   |

Escape returns to the previous screen without saving (equivalent to [Cancel]).

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>
