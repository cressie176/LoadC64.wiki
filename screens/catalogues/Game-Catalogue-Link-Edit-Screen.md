## Primary Purpose

Edit the ID for an existing catalogue link.

## Main Screen Design

### Standard mode

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Catalogues > <Catalogue Name>                        [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  ID                                                                    │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ 243_                    │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  [Save]   [Cancel]                                                     │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Import mode

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Catalogues > <Catalogue Name>              [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  ID                                                                    │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ 243_                    │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  [Save]   [Cancel]                                                     │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the game, the catalogue being edited, and provide a back action<br/>

- In standard mode the title is `<Game Title> > Catalogues > <Catalogue Name>`.
- In import mode the title is `Import Games > <Title> > Catalogues > <Catalogue Name>`.
- See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

### [Back] CTA

Returns to the [Game Catalogue Links screen](Game-Catalogue-Links-Screen) without saving.

## FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Edit the ID for the existing catalogue link<br/>

The catalogue name is fixed and shown in the breadcrumb only. The ID field is pre-populated with the current value.

| Field | Type | Required | Notes              |
|-------|------|----------|--------------------|
| ID    | Text | Yes      | Must not be empty. |

### [Save] CTA

Saves the updated ID and returns to the [Game Catalogue Links screen](Game-Catalogue-Links-Screen).

### [Cancel] CTA

Discards changes and returns to the [Game Catalogue Links screen](Game-Catalogue-Links-Screen).

## BOTTOM BAR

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

## Validation Rules

| Name | Type   | Required | Notes              |
|------|--------|----------|--------------------|
| ID   | String | Yes      | Must not be empty. |
