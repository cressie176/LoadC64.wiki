## Primary Purpose

Link a game to an external source by selecting the source and entering its ID.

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
│  │  Source                                                                │  │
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

In import mode the top bar title is `Import – <title> – Add Source`.

## TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the game and the current action<br/>

In standard mode the title is `<Game Title> – Add Source`. In import mode the title is `Import – <title> – Add Source`, where `<title>` is the game title from the Load!64 Catalogue for recognised games, or the ROM filename for unrecognised games.

### [Back] CTA

Returns to the [Game Sources screen](Game-Sources-Screen) without saving.

## FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Select a source and enter the ID to link<br/>

| Field  | Type     | Required | Notes                                                                 |
|--------|----------|----------|-----------------------------------------------------------------------|
| Source | Dropdown | Yes      | Lists only sources not yet linked to this game. Defaults to the first available source alphabetically. |
| ID     | Text     | Yes      | Must not be empty.                                                    |

### [Save] CTA

Saves the source association and returns to the [Game Sources screen](Game-Sources-Screen).

### [Cancel] CTA

Discards changes and returns to the [Game Sources screen](Game-Sources-Screen).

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

| Name   | Type   | Required | Notes              |
|--------|--------|----------|--------------------|
| Source | String | Yes      | Must not be empty. |
| ID     | String | Yes      | Must not be empty. |
