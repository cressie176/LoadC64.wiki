## Primary Purpose

Add or edit a keyboard remapping for a profile or launch configuration.

## Main Screen Design

When adding a new mapping:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> Key Mappings                                                        │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Host Key        │ —                                           \/ │   │  │
│  │                   └────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Machine Key     │ —                                           \/ │   │  │
│  │                   └────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  │   [Save]   [Cancel]                                                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When editing an existing mapping:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> Key Mappings                                                        │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Host Key        │ Esc                                         \/ │   │  │
│  │                   └────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Machine Key     │ RUN/STOP                                    \/ │   │  │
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
**Purpose:** Identify the owner of this key mapping<br/>

### FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Select the host key and the machine key it maps to<br/>

Fields are pre-populated when editing an existing mapping, or unset when adding a new one.

#### Host Key

Dropdown of available host keys displayed using their human-readable labels (e.g. `Esc`, `Left Arrow`, `Caps Lock`). This is the physical key the user presses.

When adding a new mapping, host keys already mapped by the current owner are excluded from the dropdown. When editing an existing mapping, the current host key remains available.

#### Machine Key

Dropdown of all C64 machine keys displayed using their human-readable labels (e.g. `RUN/STOP`, `CRSR LEFT`, `C=`). This is the C64 key that VICE will register.

### [Save] / [Cancel]

- [Save] saves the mapping and returns to the [Key Mapping List screen](Key-Mapping-List-Screen).
- [Cancel] discards changes and returns to the [Key Mapping List screen](Key-Mapping-List-Screen).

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

- When adding: both dropdowns are unset on entry. Host keys already mapped by the current owner are excluded. [Save] creates the mapping and returns to the [Key Mapping List screen](Key-Mapping-List-Screen).
- When editing: both dropdowns are pre-populated. The current host key is not excluded from the Host Key dropdown. [Save] updates the mapping and returns to the [Key Mapping List screen](Key-Mapping-List-Screen).
- [Cancel] or Escape discards changes and returns to the [Key Mapping List screen](Key-Mapping-List-Screen).
- If validation fails, the error is shown in the bottom bar and the form remains open.

### Validation Rules

| Name        | Type     | Required | Notes                    |
|-------------|----------|----------|--------------------------|
| Host Key    | Dropdown | Yes      | Must be selected.        |
| Machine Key | Dropdown | Yes      | Must be selected.        |
