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
│  │                                                                        │  │
│  │ Automatically inherit configuration from the following profiles:       │  │
│  │                                                                        │  │
│  │ > [x] Fast Load                                                        │  │
│  │   [ ] Adventure                                                        │  │
│  │   [x] Multiplayer                                                      │  │
│  │                                                                        │  │
│  │ Automatically inherit configuration from the default profiles:         │  │
│  │                                                                        │  │
│  │   [x] Default → Fast Load                                              │  │
│  │                                                                        │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [Save]  [Cancel]                                                            │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

With a named profile highlighted that is already included implicitly via the Default row:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Included via default. Select explicitly to inherit regardless of default.   │
└──────────────────────────────────────────────────────────────────────────────┘
```

With the default option highlighted:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Inherited configuration will change if the default profile changes.         │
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
│  │ > [x] Default → <default profile name>                                 │  │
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
**Order:** Named profiles alphabetically, then a blank separator row, then the Default row last<br/>
**Purpose:** Select which profiles are assigned to this game<br/>

Named profiles appear alphabetically at the top. A blank separator row visually separates them from the **Default** row, which is always last. Each row shows:

- A checkbox indicating current pending state (`[x]` selected, `[ ]` unselected)
- Profile name

The Default row is labelled `Default → <name>` where `<name>` is the name of the profile currently marked as the default. This makes clear that it is a pointer — selecting it means "apply whatever the default profile is at launch time", not a specific named profile. If no default profile exists, the row is hidden.

The Default row reflects `inherit_default_profile` on the launch configuration. When checked, the default profile is applied automatically before any explicitly assigned profiles. When unchecked, it is not applied automatically.

A named profile that is also the current default can still be selected explicitly. Selecting it explicitly pins that profile regardless of whether the default changes in future. When the highlighted named profile is already included implicitly via the Default row, the bottom bar shows a tip explaining this distinction.

Selecting any row toggles its pending state. No changes are saved until [Save] is activated.

## [Save] / [Cancel]

- [Save] updates the game's assigned profiles to match the checked state and returns to the previous screen.
- [Cancel] discards all pending changes and returns to the previous screen.

## Navigation

**Focus regions and Tab order:** LIST → [Save] / [Cancel] → LIST

| Region            | Entry focus                                        |
|-------------------|----------------------------------------------------|
| LIST              | First named profile (or Default row if none exist) |
| [Save] / [Cancel] | [Save]                                             |

Escape returns to the previous screen without saving (equivalent to [Cancel]).

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Show a contextual tip when the highlighted named profile is already included implicitly via the Default row<br/>

When the highlighted named profile is the current default and the Default row is checked:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Included via default. Select explicitly to pin regardless of default.       │
└──────────────────────────────────────────────────────────────────────────────┘
```

Otherwise the bottom bar is empty.
