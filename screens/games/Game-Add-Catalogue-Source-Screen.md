## Primary Purpose

Link a game to a third party catalogue by selecting the catalogue and entering its ID.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Add Source                                           [Back]  │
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

In standard mode the title is `<Game Title> – Add Source`. In import mode the title is `Import – <Title>`, where `<Title>` is the game title from the Load!64 Catalogue for recognised games, or the ROM filename for unrecognised games.

### Import mode

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import – <Title>                                             [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
```


### [Back] CTA

Returns to the [Game Catalogue Sources List screen](Game-Catalogue-Sources-List-Screen) without saving.

## FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Select a catalogue and enter the ID to link<br/>

| Field     | Type     | Required | Notes                                                                              |
|-----------|----------|----------|------------------------------------------------------------------------------------|
| Catalogue | Dropdown | Yes      | Lists only catalogues not yet linked to this game. Defaults to the first available catalogue alphabetically. |
| ID        | Text     | Yes      | Must not be empty.                                                                 |

### [Save] CTA

Saves the catalogue link and returns to the [Game Catalogue Sources List screen](Game-Catalogue-Sources-List-Screen).

### [Cancel] CTA

Discards changes and returns to the [Game Catalogue Sources List screen](Game-Catalogue-Sources-List-Screen).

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
