## Primary Purpose

Add or edit an autosave schedule for a profile or launch configuration.

## Main Screen Design

When adding a new schedule:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> Autosave Schedules                                                  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌──────────────────┐  ┌───────────────────────────┐  │  │
│  │   Every           │ _                │  │ seconds               \/  │  │  │
│  │                   └──────────────────┘  └───────────────────────────┘  │  │
│  │                                                                        │  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Keep            │ _                                              │   │  │
│  │                   └────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  │   [Save]   [Cancel]                                                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When editing an existing schedule:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> Autosave Schedules                                                  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌──────────────────┐  ┌──────────────────────────┐   │  │
│  │   Every           │ 10_              │  │ seconds              \/  │   │  │
│  │                   └──────────────────┘  └──────────────────────────┘   │  │
│  │                                                                        │  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Keep            │ 6_                                             │   │  │
│  │                   └────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  │   [Save]   [Cancel]                                                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the owner of this schedule<br/>

### FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Enter or edit the frequency and retention for this autosave schedule<br/>

Fields are pre-populated when editing an existing schedule, or empty/defaulted when adding a new one.

#### Every (amount and unit)

Two fields that together define how often to take an autosave snapshot:

- **Amount** — a positive integer text input (e.g. `10`, `5`)
- **Unit** — a dropdown with options: `seconds`, `minutes`, `hours`

The unit defaults to `seconds` when adding a new schedule.

#### Keep

How many autosave snapshots to retain for this schedule. When the count exceeds this number, the oldest snapshot is deleted. Must be a positive integer.

### [Save] / [Cancel]

- [Save] saves the schedule and returns to the [Autosave Schedule List screen](Autosave-Schedule-List-Screen).
- [Cancel] discards changes and returns to the [Autosave Schedule List screen](Autosave-Schedule-List-Screen).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display validation errors<br/>

After a validation error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Error message>                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Behaviour

- When adding: amount and keep are empty, unit defaults to `seconds`. [Save] creates the schedule and returns to the [Autosave Schedule List screen](Autosave-Schedule-List-Screen).
- When editing: all fields are pre-populated. [Save] updates the schedule and returns to the [Autosave Schedule List screen](Autosave-Schedule-List-Screen).
- [Cancel] or Escape discards changes and returns to the [Autosave Schedule List screen](Autosave-Schedule-List-Screen).
- If validation fails, the error is shown in the bottom bar and the form remains open.

### Validation Rules

| Name   | Type    | Required | Notes                         |
|--------|---------|----------|-------------------------------|
| Amount | Integer | Yes      | Must be a positive integer.   |
| Unit   | Dropdown | Yes     | Must be selected.             |
| Keep   | Integer | Yes      | Must be a positive integer.   |
