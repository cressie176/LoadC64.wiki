## Primary Purpose

Assign or remove controllers for a profile or launch configuration.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> Controllers                                                         │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > [x] Logitech Dual Action                                             │  │
│  │   [x] Xbox Wireless Controller                                         │  │
│  │   [ ] DualShock 4                                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no controllers have been configured:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> Controllers                                                         │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  No controllers configured. Add controllers from the Admin Hub.              │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the owner these controllers are being assigned to<br/>

`<Owner>` is the name of the profile or launch configuration.

### LIST

**Type:** Multi-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Selected controllers first, then unselected. Alphabetically by device name with those groups<br/>
**Purpose:** Assign or remove controllers for this owner<br/>

All configured controllers are shown regardless of whether they are currently connected. Each row shows:
- A checkbox indicating whether the controller is currently assigned (`[x]` assigned, `[ ]` unassigned)
- Device name

Selecting a row toggles the assignment immediately. No confirmation is required.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after toggling a controller assignment<br/>

After assigning a controller:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Device Name> assigned                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```

After removing a controller:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Device Name> removed                                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Behaviour

- Changes take effect immediately on toggle; there is no pending state to confirm or cancel.
