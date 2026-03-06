## Primary Purpose

Map or unmap a physical control name and event to a canonical control name within a controller family.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Family Name>                                                     [Delete]  │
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
│  <Family Name>                                                     [Delete]  │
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

### Behaviour

- The Canonical Name is read-only, determined by the entry selected on the Controller Family Detail screen.
- Control Name and Event are pre-populated with the current values if the canonical name is already mapped, or empty if unmapped.
- [Capture] enters capture mode. While in capture mode, normal joystick navigation is suspended and Load!64 listens for the next controller event.
- Both digital events (buttons, d-pad directions) and analog events (thumbstick axes, triggers) are accepted. However, analog events below a minimum threshold are ignored to filter out resting-position noise.
- The first accepted event populates the Event field and capture mode exits automatically, restoring normal navigation.
- [Cancel] (shown in place of [Capture] during capture mode) or Escape exits capture mode without changing the Event field.
- [Save] saves the mapping and returns to the Controller Family Detail screen.
- [Cancel] (in the form footer) discards changes and returns to the Controller Family Detail screen.
- [Delete] removes the mapping for this canonical name, leaving it unmapped, and returns to the Controller Family Detail screen. Only shown when the canonical name is currently mapped.
- If validation fails, the error is shown in the bottom bar and the form remains open.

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

| Name         | Type   | Required | Notes                                                                                        |
|--------------|--------|----------|----------------------------------------------------------------------------------------------|
| Control Name | String | Yes      | Must be unique within the controller family                                                  |
| Event        | String | Yes      | A given event identifier must map to at most one canonical name within the controller family |
