## Primary Purpose

Confirm or edit the catalogue entry ID and trigger a fetch of metadata and media from the selected catalogue.

## Main Screen Design

### Import mode

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Game Info > Catalogues > <Catalogue Name>  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  <Catalogue Name> ID *                                                 │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ 243_                    │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  [Fetch]   [Cancel]                                                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Simple edit mode

Reached from [Game Catalogue Selection screen](Game-Catalogue-Selection-Screen) when editing from Game Management.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Game Info > Catalogues > <Catalogue Name>            [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  <Catalogue Name> ID *                                                 │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ 243_                    │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  [Fetch]   [Cancel]                                                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Fetching state

While the fetch is in progress the form is non-interactive and the bottom bar shows a progress message.

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Fetching from <Catalogue Name>…                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Back] CTA<br/>
**Interactive:** [Back] CTA<br/>
**Purpose:** Show navigation context and provide a back action<br/>

- In import mode the title is `Import Games > <Title> > Game Info > Catalogues > <Catalogue Name>`.
- In simple edit mode the title is `<Game Title> > Game Info > Catalogues > <Catalogue Name>`.
- See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

### [Back] CTA

Returns to the [Game Catalogue Selection screen](Game-Catalogue-Selection-Screen).

## FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Confirm or edit the catalogue entry ID and trigger the fetch<br/>

The ID field is pre-populated if a source ID is already known for this game and catalogue. If no ID is known, the field is empty.

If the user edits the ID and [Fetch] succeeds, the new ID is saved as the catalogue source for this game, replacing any previously stored ID. If no source record existed, one is created.

### [Fetch] / [Cancel]

- [Fetch] validates the ID, then triggers a fetch from the selected catalogue using the Pattern B async operation (see [User Experience](User-Experience)). On success, returns to the [Game Info Edit screen](Game-Info-Edit-Screen) with the fetched values loaded into the imported column.
- [Cancel] discards any edits and returns to the [Game Catalogue Selection screen](Game-Catalogue-Selection-Screen).

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display fetch progress and validation errors<br/>

While fetching:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Fetching from <Catalogue Name>…                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

After a validation error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Error message>                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

After a fetch error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Could not fetch from <Catalogue Name>. Check the ID and try again.          │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Validation Rules

| Name             | Type   | Required | Notes          |
|------------------|--------|----------|----------------|
| <Catalogue> ID   | String | Yes      | Must not be empty. |
