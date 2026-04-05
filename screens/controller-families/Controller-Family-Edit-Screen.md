## Primary Purpose

Create a new controller family template, or rename an existing one.

## Main Screen Design

When adding a new family:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Controller Families > Add                                                   │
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

When renaming an existing family:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Controller Family > Logitech                                                │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ Logitech_                                                              │  │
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
**Purpose:** Identify whether a new family is being created or an existing one renamed<br/>

### NAME INPUT

**Type:** Text input<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Enter or edit the family name<br/>

### [Save] / [Cancel]

- [Save] validates and saves the name. On success, navigates to the [Control List screen](Control-List-Screen) for the new family (when adding) or returns to the [Controller Family List screen](Controller-Family-List-Screen) (when renaming).
- [Cancel] discards changes and returns to the previous screen.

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

| Name        | Type   | Required | Notes                                                            |
|-------------|--------|----------|------------------------------------------------------------------|
| Family Name | String | Yes      | Must not be empty and must not duplicate an existing family name |
