## Primary Purpose

Create a new user-defined game compilation, or rename an existing one.

## Main Screen Design

When adding a new compilation:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Compilations > Add                                                          │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ _                                                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [Save]   [Cancel]                                                           │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When renaming an existing compilation:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Compilation > Favourites                                                    │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ Favourites_                                                            │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [Save]   [Cancel]                                                           │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify whether a new compilation is being created or an existing one renamed<br/>

### NAME INPUT

**Type:** Text input<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Enter or edit the compilation name<br/>

### [Save] / [Cancel]

When reached from the Compilation List screen (standard mode):

- [Save] validates and saves the name. On success, navigates to the [Compilation Details screen](Compilation-Details-Screen) (when adding) or returns to the [Compilation List screen](Compilation-List-Screen) (when renaming).
- [Cancel] discards changes and returns to the [Compilation List screen](Compilation-List-Screen).

When reached from the Import Compilations screen (import mode):

- [Save] validates and saves the name. On success, creates the compilation and returns to the [Import Compilations screen](Import-Compilations-Screen) with the new compilation pre-selected.
- [Cancel] discards changes and returns to the [Import Compilations screen](Import-Compilations-Screen).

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

- When adding: input is empty on entry.
- When renaming: input is pre-populated with the current name.
- If validation fails, the error is shown in the bottom bar and the form remains open.

### Validation Rules

| Name             | Type   | Required | Notes                                                                                       |
|------------------|--------|----------|---------------------------------------------------------------------------------------------|
| Compilation Name | String | Yes      | Must not be empty, must not be "All Games", must not duplicate an existing compilation name |
