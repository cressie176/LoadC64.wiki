## Primary Purpose

Specify a third-party source and ID to fetch metadata and media for a game.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import – Third Party ID                                                     │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Source          │ MobyGames                                   \/ │   │  │
│  │                   └────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   ID              │ _                                              │   │  │
│  │                   └────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [Fetch]                                                                     │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Fetch] CTA only<br/>
**Interactive:** [Fetch] CTA only<br/>
**Purpose:** Identify the current step and trigger the fetch<br/>

### [Fetch] CTA

Validates the form and fetches metadata and media from the specified source. On success, navigates to the [Game Info screen](Game-Info-Screen) in import mode. On failure, displays an error in the bottom bar.

### FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>

#### Source

Dropdown of supported third-party sources not already associated with this game:

| Value      | Label      |
|------------|------------|
| mobygames  | MobyGames  |
| launchbox  | Launchbox  |
| gamebase64 | GameBase64 |

#### ID

The identifier for the game on the selected source. Free-text input. The expected format varies by source (e.g. a numeric ID for MobyGames).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display validation and fetch errors<br/>

After a validation or fetch error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Error message>                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Validation Rules

| Name   | Type     | Required | Notes              |
|--------|----------|----------|--------------------|
| Source | Dropdown | Yes      | Must be selected.  |
| ID     | String   | Yes      | Must not be empty. |
