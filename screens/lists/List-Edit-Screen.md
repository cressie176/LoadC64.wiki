## Primary Purpose

Create a new user-defined game list, or rename an existing one.

## Main Screen Design

CLAUDE: Add the concept of a Hot Key which will quickly add a game to a list from the carousel. You may need to update navigation/Game-List-Navigation.md too, although strictly this isn't navigation

When adding a new list:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Add List                                                                    │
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

When renaming an existing list:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Rename List                                                                 │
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
**Purpose:** Identify whether a new list is being created or an existing one renamed<br/>

### NAME INPUT

**Type:** Text input<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Enter or edit the list name<br/>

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

- When adding: input is empty on entry. Enter creates the list and navigates to the [List Detail screen](List-Detail-Screen).
- When renaming: input is pre-populated with the current name. Enter saves the new name and returns to the [List List screen](List-List-Screen).
- Escape cancels and returns to the [List List screen](List-List-Screen) without making changes.
- If validation fails, the error is shown in the bottom bar and the input remains open.

### Validation Rules

| Name      | Type   | Required | Notes                                                                              |
|-----------|--------|----------|------------------------------------------------------------------------------------|
| List Name | String | Yes      | Must not be empty, must not be "All Games", must not duplicate an existing list name |
