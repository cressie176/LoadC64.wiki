## Primary Purpose

Create a new reusable launch configuration profile.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Add Profile                                                                 │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│        ┌──────────────────────────────────────────────────────────────────┐  │
│  Name  │ _                                                                │  │
│        └──────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [Save]   [Cancel]                                                           │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│                                                                              │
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
**Purpose:** Enter the name for the new profile<br/>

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

### [Save] / [Cancel]

- [Save] derives the slug from the name, creates the profile file, and navigates to the Profile Detail screen for the new profile.
- [Cancel] discards the input and returns to the Profiles screen.

### Behaviour

- If validation fails, the error is shown in the bottom bar and the form remains open.

### Validation Rules

| Name | Type   | Required | Notes                                                                  |
|------|--------|----------|------------------------------------------------------------------------|
| Name | String | Yes      | Must not be empty; derived slug must not duplicate an existing profile |
