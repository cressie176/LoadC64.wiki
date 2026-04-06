## Primary Purpose

Assign or remove the controller family for a specific device.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Controllers > <Device Name> > Controller Family                     [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ Logitech_                                                           \/ │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [Save]   [Cancel]                                                           │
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

Returns to the previous screen without saving.

### FORM

**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Select and save the controller family assignment<br/>

#### Family dropdown

Pre-populated with the currently assigned family, or `None` if no family is assigned. Options are all defined controller families in alphabetical order, with `None` last.

#### [Save] / [Cancel]

- [Save] saves the assignment and returns to the [Controller Detail screen](Controller-Detail-Screen).
- [Cancel] discards changes and returns to the [Controller Detail screen](Controller-Detail-Screen).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>
