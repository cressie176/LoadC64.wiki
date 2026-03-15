## Primary Purpose

View and manage autosave schedules for a profile or launch configuration.

## Main Screen Design

When used for a profile:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> Autosave Schedules                                 [Add]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Every 10 seconds   Keep 6                                            │  │
│  │   Every 5 minutes    Keep 12                                           │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When used for a launch configuration:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> Autosave Schedules                       [Add]  [Toggle]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > [x] Every 10 seconds   Keep 6    —                                   │  │
│  │   [x] Every 5 minutes    Keep 12   Profile: Default                    │  │
│  │   [ ] Every 30 minutes   Keep 4    Profile: Default                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no schedules exist:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> Autosave Schedules                                           [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Select Add to add an autosave schedule.                                     │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no schedules exist, [Toggle] and [Delete] are not shown.

### TOP BAR

**Focusable:** [Add], [Toggle], and [Delete] CTAs only (as applicable)<br/>
**Interactive:** [Add], [Toggle], and [Delete] CTAs only (as applicable)<br/>
**Purpose:** Display the owner name and provide actions to manage autosave schedules<br/>

`<Owner>` is the name of the profile or launch configuration.

[Toggle] and the enabled/disabled checkbox column are only shown in the launch configuration context. [Delete] is disabled when the focused row is inherited from a profile.

When no schedules exist, only [Add] is shown.

### [Add] CTA

Navigates to the [Autosave Schedule Edit screen](Autosave-Schedule-Edit-Screen) with empty fields.

### [Toggle] CTA

Launch configuration context only. Enables the focused schedule if it is currently disabled, or disables it if currently enabled. Applies to both owned and inherited schedules. Takes effect immediately with no confirmation step.

### [Delete] CTA

Disabled when the focused row is inherited from a profile. When active, opens a confirmation overlay before deleting the focused schedule.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete this schedule?        │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                              |
|--------|------------------------------------------------------------------------|
| Yes    | Delete the schedule and return focus to the list                       |
| No     | Close the overlay and return focus to the list                         |

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** By frequency ascending (most frequent first)<br/>
**Purpose:** View and manage autosave schedules<br/>

Each row shows:
- In the launch configuration context only: a checkbox indicating whether the schedule is enabled (`[x]` enabled, `[ ]` disabled)
- Frequency in human-readable form (e.g. `Every 10 seconds`, `Every 5 minutes`)
- Retention count (e.g. `Keep 6`)
- In the launch configuration context only: Source — `—` if defined on the current launch configuration, or `Profile: <Name>` if inherited

Selecting an owned row navigates to the [Autosave Schedule Edit screen](Autosave-Schedule-Edit-Screen) pre-populated with its values.

Selecting an inherited row (launch configuration context only) does nothing — use [Toggle] to enable or disable it.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display contextual hints and confirmation messages<br/>

When an inherited row is focused (launch configuration context only):

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Inherited from Profile: <Name>. Use Toggle to enable or disable.            │
└──────────────────────────────────────────────────────────────────────────────┘
```

After saving a schedule:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Schedule saved                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

After deleting a schedule:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Schedule deleted                                                            │
└──────────────────────────────────────────────────────────────────────────────┘
```

After enabling a schedule:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Schedule enabled                                                            │
└──────────────────────────────────────────────────────────────────────────────┘
```

After disabling a schedule:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Schedule disabled                                                           │
└──────────────────────────────────────────────────────────────────────────────┘
```
