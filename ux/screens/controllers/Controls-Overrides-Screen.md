## Primary Purpose

View and edit control mapping overrides for a specific controller device.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Controls                                                             [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CONTROLS LIST                                                               │
│  ┌──────────────────────────────────────────────────────────────────────┐    │
│  │ > A    button_south    button_1   (overriden)                        │    │
│  │   B    button_east     button_0   (overriden)                        │    │
│  │   X    button_west     button_2   (from <Family Name>)               │    │
│  └──────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Add] CTA only<br/>
**Interactive:** [Add] CTA only<br/>
**Purpose:** Display the section title and provide an action to add a new control override<br/>

### CONTROLS LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** As defined in the merged controller configuration (family order, with overrides in place)<br/>
**Purpose:** View and edit individual control mapping overrides<br/>

Each row shows:
- Control name (label printed on the physical button, e.g. "A")
- Canonical name (Load!64 canonical control, e.g. `button_south`)
- Event identifier (OS event, e.g. `button_0`)
- Source indicator: `(override)` for controller-level entries, `(from <Family Name>)` for inherited entries

Selecting an `(overriden)` entry opens the Control Editor overlay for that entry.

Selecting a `(from <Family Name>)` entry opens the Control Editor overlay pre-populated with the family's values. Saving creates a new override in the controller configuration.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after saving or removing a control override<br/>

After saving an override:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Control Name> override saved                                               │
└──────────────────────────────────────────────────────────────────────────────┘
```

After removing an override:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Control Name> override deleted                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

### [Add] CTA

Opens the Control Editor overlay with an empty form to create a new control override.

### Control Editor Overlay

Inline editor for a single control override. Follows the same layout and behaviour as the [Control Editor screen](../controller-families/Control-Editor-Screen.md) in the Controller Families section.

Fields are pre-populated with either the existing override values, the family's values (when creating an override from a `(from family)` entry), or empty (when adding a new override via [Add]).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Controls                                                 [Delete Override]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CONTROL EDITOR                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Control Name    │ A_                                             │   │  │
│  │                   └────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  │   Canonical Name  ┌────────────────────────────────────────────────┐   │  │
│  │                   │ button_south                                \/ │   │  │
│  │                   └────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  │                   ┌───────────────────────────────────────┐            │  │
│  │   Event           │ button_0                              │ [Capture]  │  │
│  │                   └───────────────────────────────────────┘            │  │
│  │                                                                        │  │
│  │   [Save]   [Cancel]                                                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

#### Behaviour

- [Save] saves the override in the controller configuration file and returns to the Controls Overrides screen.
- [Cancel] discards changes and returns to the Controls Overrides screen.
- [Delete Override] is only shown when editing an existing override. Deletes the control entry from the controller configuration, restoring inheritance from the family, and returns to the Controls Overrides screen.
- If validation fails, the error is shown in the bottom bar and the form remains open.
