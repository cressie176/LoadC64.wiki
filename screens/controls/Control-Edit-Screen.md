## Primary Purpose

Add or edit a control mapping for a controller family or a controller device.

## Main Screen Design

When used for a controller family:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  Controller Families > <Family Name> > Controls > <Canonical Name>           │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CONTROL EDITOR                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │  Control Name     │ _                                               │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │  Canonical Name   │ Button South                                 \/ │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │                   ┌───────────────────────────────────────┐            │  │
│  │  Event            │ button_0                              │ [Capture]  │  │
│  │                   └───────────────────────────────────────┘            │  │
│  │                                                                        │  │
│  │  [Save]   [Cancel]                                                     │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When used for a controller device:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  Controllers > <Device Name> > Controls > <Canonical Name>                   │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CONTROL EDITOR                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │  Control Name     │ _                                               │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │  Canonical Name   │ Button South                                 \/ │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │                   ┌───────────────────────────────────────┐            │  │
│  │  Event            │ button_0                              │ [Capture]  │  │
│  │                   └───────────────────────────────────────┘            │  │
│  │                                                                        │  │
│  │  [Save]   [Cancel]                                                     │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When capture mode is active (top bar title follows the same context rules as above):

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  Controller Families > <Family Name> > Controls > <Canonical Name>           │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CONTROL EDITOR                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │  Control Name     │ A_                                              │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │  Canonical Name   │ Button South                                 \/ │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │                   ┌───────────────────────────────────────┐            │  │
│  │  Event            │ Waiting...                            │ [Cancel]   │  │
│  │                   └───────────────────────────────────────┘            │  │
│  │                                                                        │  │
│  │  [Save]   [Cancel]                                                     │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Press a control to capture. Escape to cancel.                               │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the owner of this mapping<br/>

The title is `Controller Families > <Family Name> > Controls > <Canonical Name>` in the family context, or `Controllers > <Device Name> > Controls > <Canonical Name>` in the controller context.

### CONTROL EDITOR

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Edit the control name, canonical name, and event for a single mapping<br/>

#### Control Name

Free-text label printed on the physical button (e.g. `A`). Pre-populated when editing an existing mapping; empty when adding.

#### Canonical Name

Dropdown of all canonical control names displayed in human-readable form (e.g. `Button South`, `D-Pad Up`). Behaviour differs by context:

| Context           | Behaviour                                                                |
|-------------------|--------------------------------------------------------------------------|
| Controller family | Read-only. Set by the entry selected on the Control List screen          |
| Controller        | Editable. User selects the canonical name to map this control to         |

#### Event

SDL event identifier as reported at runtime (e.g. `button_0`). This is the string SDL assigns to each physical input — `button_0` means the first button reported by SDL for this device. Can be typed directly or populated via [Capture].

### [Capture] CTA

Enters capture mode. While active:

- Normal joystick navigation is suspended.
- Load!64 listens for the next controller input.
- Both digital (buttons, d-pad) and analog (sticks, triggers) events are accepted. Analog events below a minimum threshold are ignored to filter resting-position noise.
- The first accepted event populates the Event field and exits capture mode automatically.
- [Cancel] (shown in place of [Capture] while active) or Escape exits capture mode without changing the Event field.

### [Save] / [Cancel]

- [Save] saves the mapping and returns to the [Control List screen](Control-List-Screen).
- [Cancel] discards changes and returns to the [Control List screen](Control-List-Screen).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display validation errors and capture mode instructions<br/>

After a validation error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Error message>                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Validation Rules

| Name         | Type   | Required | Notes                                                                          |
|--------------|--------|----------|--------------------------------------------------------------------------------|
| Control Name | String | Yes      | Must be unique within the owner (family or controller)                         |
| Event        | String | Yes      | Must map to at most one canonical name within the owner (family or controller) |
