## Primary Purpose

Create a new user-defined game compilation, or rename an existing one.

## Main Screen Design

CLAUDE: Add the concept of a Hot Key which will quickly add a game to a compilation from the carousel. You may need to update navigation/Game-List-Navigation.md too, although strictly this isn't navigation

When adding a new compilation:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Add Compilation                                                             │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ _                                                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When renaming an existing compilation:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Rename Compilation                                                          │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ Favourites_                                                            │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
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

- When adding: input is empty on entry. Enter creates the compilation and navigates to the [Compilation Details screen](Compilation-Details-Screen).
- When renaming: input is pre-populated with the current name. Enter saves the new name and returns to the [Compilation List screen](Compilation-List-Screen).
- Escape cancels and returns to the [Compilation List screen](Compilation-List-Screen) without making changes.
- If validation fails, the error is shown in the bottom bar and the input remains open.

### Validation Rules

| Name             | Type   | Required | Notes                                                                                        |
|------------------|--------|----------|----------------------------------------------------------------------------------------------|
| Compilation Name | String | Yes      | Must not be empty, must not be "All Games", must not duplicate an existing compilation name  |
