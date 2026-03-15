## Primary Purpose

Add or edit a control mapping for a controller family or a controller device.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner>                                                           [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CONTROL EDITOR                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Control Name    │ _                                              │   │  │
│  │                   └────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Canonical Name  │ button_south                                \/ │   │  │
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

When capture mode is active:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner>                                                           [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CONTROL EDITOR                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Control Name    │ A_                                             │   │  │
│  │                   └────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Canonical Name  │ button_south                                \/ │   │  │
│  │                   └────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  │                   ┌───────────────────────────────────────┐            │  │
│  │   Event           │ Waiting...                            │ [Cancel]   │  │
│  │                   └───────────────────────────────────────┘            │  │
│  │                                                                        │  │
│  │   [Save]   [Cancel]                                                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Press a control to capture. Escape to cancel.                               │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Delete] CTA only<br/>
**Interactive:** [Delete] CTA only<br/>
**Purpose:** Identify the owner of this mapping and provide a delete action<br/>

`<Owner>` is the family name when editing a family mapping, or `<Device Name> Controls` when editing a controller mapping.

[Delete] is only shown when editing an existing mapping (not when adding a new one).

### CONTROL EDITOR

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Edit the control name, canonical name, and event for a single mapping<br/>

#### Control Name

Free-text label printed on the physical button (e.g. `A`). Pre-populated when editing an existing mapping; empty when adding.

#### Canonical Name

Dropdown of all canonical control names. Behaviour differs by context:

| Context             | Behaviour                                                                  |
|---------------------|----------------------------------------------------------------------------|
| Controller family   | Read-only. Set by the entry selected on the Controls screen                |
| Controller          | Editable. User selects the canonical name to map this control to           |

#### Event

OS event identifier (e.g. `button_0`). Can be typed directly or populated via [Capture].

### [Capture] CTA

Enters capture mode. While active:

- Normal joystick navigation is suspended.
- Load!64 listens for the next controller input.
- Both digital (buttons, d-pad) and analog (sticks, triggers) events are accepted. Analog events below a minimum threshold are ignored to filter resting-position noise.
- The first accepted event populates the Event field and exits capture mode automatically.
- [Cancel] (shown in place of [Capture] while active) or Escape exits capture mode without changing the Event field.

### [Save] / [Cancel]

- [Save] saves the mapping and returns to the previous screen.
- [Cancel] discards changes and returns to the previous screen.

### [Delete] CTA

Only shown when editing an existing mapping. Behaviour differs by context:

| Context             | Behaviour                                                                            |
|---------------------|--------------------------------------------------------------------------------------|
| Controller family   | Removes the mapping for this canonical name, leaving it unmapped                    |
| Controller          | Removes the controller-level mapping. If the control also exists in the assigned family, the family value is inherited; otherwise the control is removed entirely |

Returns to the previous screen after deletion.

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

| Name         | Type   | Required | Notes                                                                              |
|--------------|--------|----------|------------------------------------------------------------------------------------|
| Control Name | String | Yes      | Must be unique within the owner (family or controller)                             |
| Event        | String | Yes      | Must map to at most one canonical name within the owner (family or controller)     |
