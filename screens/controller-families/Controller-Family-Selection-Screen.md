## Primary Purpose

Assign or remove the controller family for a specific device.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Controllers > <Device Name> > Controller Family > Select            [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Logitech                                                             │  │
│  │   Microsoft Xbox                                                       │  │
│  │   Sony DualShock                                                       │  │
│  │   None                                                                 │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the current screen<br/>

### [Back] CTA

Returns to the previous screen.

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by family name, `None` last<br/>
**Purpose:** Select a controller family to assign to the device, or remove the current assignment<br/>

The currently assigned family (or `None` if none is assigned) is pre-selected on entry.

Selecting a family assigns it to the device and returns to the Controller Detail screen.

Selecting `None` removes the current family assignment and returns to the Controller Detail screen.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>
