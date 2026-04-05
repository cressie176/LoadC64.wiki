## Primary Purpose

Assign or remove controllers for a profile or launch configuration.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> > Controllers                                                       │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > [x] Logitech Dual Action                                             │  │
│  │   [x] Xbox Wireless Controller                                         │  │
│  │   [ ] DualShock 4                                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [Save]   [Cancel]                                                           │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no controllers have been configured:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> > Controllers                                               [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  No controllers configured. Add controllers from the Admin Hub.              │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Back] CTA only (when no controllers configured); No (otherwise)<br/>
**Interactive:** [Back] CTA only (when no controllers configured); No (otherwise)<br/>
**Purpose:** Identify the owner these controllers are being assigned to<br/>

`<Owner>` is the full breadcrumb path to the owner. i.e.

| Owner                | Owner Template       | Example                               |
|----------------------|----------------------|---------------------------------------|
| Profile              | Profiles > <Profile> | Profiles > Multiplayer > Controllers  |
| Launch Configuration | <Game Title>         | The Last Ninja > Controllers          |

When no controllers are configured, [Back] is shown as the only way to leave the screen.

### FORM

**Type:** Multi-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by device name<br/>
**Purpose:** Assign or remove controllers for this owner<br/>

All configured controllers are shown regardless of whether they are currently connected. Each row shows:
- A checkbox indicating the pending assignment state (`[x]` assigned, `[ ]` unassigned)
- Device name

Selecting a row toggles its pending state. Changes are not saved until [Save] is activated.

### [Save] / [Cancel]

- [Save] saves the controller assignments and returns to the previous screen.
- [Cancel] discards all changes and returns to the previous screen.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>
