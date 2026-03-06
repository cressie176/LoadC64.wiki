## Primary Purpose

Create a new user-defined game list.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Add List                                                                    │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │ _                                                                     │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the current screen<br/>

### NAME INPUT

**Type:** Text input<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Enter the name for the new list<br/>

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display validation errors<br/>

### Behaviour

- Entering a name and pressing Enter creates the list file and navigates to the List Detail screen for the new list (empty games list).
- Escape cancels and returns to the Lists screen.
- The name must not be empty, must not be "All Games", and must not duplicate an existing list name.
- If validation fails, the error is shown in the bottom bar and the input remains open.

### Validation Rules

| Name | Type   | Required | Notes                                                          |
|------|--------|----------|----------------------------------------------------------------|
| Name | String | Yes      | Must not be empty, "All Games", or duplicate an existing list  |
