## Primary Purpose

Create a new reusable launch configuration profile, or rename an existing one.

## Main Screen Design

When adding a new profile:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Add Profile                                                                 │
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

When renaming an existing profile:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Rename Profile                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ Multiplayer_                                                           │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify whether a new profile is being created or an existing one renamed<br/>

### NAME INPUT

**Type:** Text input<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Enter or edit the profile name<br/>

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

- When adding: input is empty on entry. Enter creates the profile and navigates to the Profile Detail screen.
- When renaming: input is pre-populated with the current name. Enter saves the new name and returns to the Profiles screen.
- Escape cancels and returns to the Profiles screen without making changes.
- If validation fails, the error is shown in the bottom bar and the input remains open.

### Validation Rules

| Name         | Type   | Required | Notes                                                         |
|--------------|--------|----------|---------------------------------------------------------------|
| Profile Name | String | Yes      | Must not be empty and must not duplicate an existing profile name |
