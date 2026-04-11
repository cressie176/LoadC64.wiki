## Primary Purpose

Link a game to a third-party catalogue by selecting the catalogue and entering its ID.

## Main Screen Design

### Standard mode

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Catalogues > Add                                     [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  Catalogue                                                             │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ MobyGames            \/ │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  ID                                                                    │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ _                       │                                           │  │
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
│  Import Games > <Title> > Catalogues > Add                           [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  Catalogue                                                             │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ MobyGames            \/ │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  ID                                                                    │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ _                       │                                           │  │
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
**Purpose:** Identify the game and the current action<br/>

- In standard mode the title is `<Game Title> > Catalogues > Add`.
- In import mode the title is `Import Games > <Title> > Catalogues > Add`.
- See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

### [Back] CTA

Returns to the [Game Catalogue Links screen](Game-Catalogue-Links-Screen) without saving.

## FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Select a catalogue and enter the ID to link<br/>

| Field     | Type     | Required | Notes                                                                                               |
|-----------|----------|----------|-----------------------------------------------------------------------------------------------------|
| Catalogue | Dropdown | Yes      | Lists only catalogues not yet linked to this game. Defaults to the first available alphabetically.  |
| ID        | Text     | Yes      | Must not be empty.                                                                                  |

### [Save] CTA

Saves the catalogue link and returns to the [Game Catalogue Links screen](Game-Catalogue-Links-Screen).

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

| Name      | Type   | Required | Notes              |
|-----------|--------|----------|--------------------|
| Catalogue | String | Yes      | Must not be empty. |
| ID        | String | Yes      | Must not be empty. |
