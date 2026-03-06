## Primary Purpose

Create a new controller family template.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Add Controller Family                                                       │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│       ┌──────────────────────────────────────────────────────────────────┐   │
│  Name │ _                                                                │   │
│       └──────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  [Save]   [Cancel]                                                           │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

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

### Validation Rules

| Name | Type   | Required | Notes                   |
|------|--------|----------|-------------------------|
| Name | String | Yes      | Must be unique          |

### Behaviour

- Entering a valid name and saving creates the family file and navigates to the Controller Family Detail screen for the new family (with an unconfigured controls list).
- If validation fails, the error is shown in the bottom bar and the form remains open.
