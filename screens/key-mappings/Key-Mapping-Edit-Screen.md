## Primary Purpose

Add or edit a keyboard remapping for a profile or launch configuration.

## Main Screen Design

When adding a new mapping:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> > Key Mappings > Add                                                │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │  Host Key         │ —                                            \/ │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │  Machine Key      │ —                                            \/ │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │  [Save]   [Cancel]                                                     │  │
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
│  <Owner> > Key Mappings > <Host Key> > Edit                                  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │  Host Key         │ Esc                                          \/ │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │  Machine Key      │ RUN/STOP                                     \/ │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │  [Save]   [Cancel]                                                     │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the owner and the key mapping being edited<br/>

`<Owner>` is the full breadcrumb path to the owner. i.e.

| Owner                | Owner Template        | Add Example                                 |  Edit Example                                      |
|----------------------|-----------------------|---------------------------------------------|----------------------------------------------------|
| Profile              | Profiles > <Profile>  | Profiles > Multiplayer > Key Mappings > Add | Profiles > Multiplayer > Key Mappings > Esc > Edit |
| Launch Configuration | <Game Title>          | The Last Ninja > Key Mappings > Add         | The Last Ninja > Key Mappings > Esc > Edit         |


### FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Select the host key and the machine key it maps to<br/>

Fields are pre-populated when editing an existing mapping, or unset when adding a new one.

#### Host Key

Dropdown of available host keys displayed using their human-readable labels (e.g. `Esc`, `Left Arrow`, `Caps Lock`). This is the physical key the user presses. Keys are listed in five groups: Special Keys, Function Keys, Letter Keys, Number Keys, Symbol Keys.

When adding a new mapping, host keys already mapped by the current owner are excluded from the dropdown. When editing an existing mapping, the current host key remains available.

#### Machine Key

Dropdown of all machine keys displayed using their human-readable labels (e.g. `RUN/STOP`, `CRSR LEFT`, `C=`). This is the machine key that VICE will register. Keys are listed in five groups: Special Keys, Function Keys, Letter Keys, Number Keys, Symbol Keys.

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

- When adding: both dropdowns are unset. Host keys already mapped by the current owner are excluded from the Host Key dropdown.
- When editing: both dropdowns are pre-populated. The current host key is not excluded from the Host Key dropdown.
- If validation fails, the error is shown in the bottom bar and the form remains open.

### Validation Rules

| Name        | Type     | Required | Notes                    |
|-------------|----------|----------|--------------------------|
| Host Key    | Dropdown | Yes      | Must be selected.        |
| Machine Key | Dropdown | Yes      | Must be selected.        |
