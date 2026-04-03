## Primary Purpose

Select where to import game metadata and media from.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import – External ID                                                        │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Import game metadata and media from:                                        │
│                                                                              │
│  SOURCE                                                                      │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > ○  GameBase64         243_                                           │  │
│  │   ○  MobyGames          _                                              │  │
│  │   ○  Launchbox          —                                              │  │
│  │   ○  None                                                           │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [Proceed]                                                                   │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the current step<br/>

## SOURCE

**Type:** Single-selection vertical list (radio)<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Source alphabetic order, followed by "None", <br/>
**Purpose:** Select where to import game metadata and media from<br/>

Every supported source is always shown. Each row displays a radio indicator, the source name, and the linked ID. The ID is pre-populated from the catalogue where available.

The ID on a source row is editable. Navigating to a source row and pressing a character key opens the ID field for editing. The edited value is used when [Proceed] is activated. Editing an ID does not change the selection — the user must select the row to make it the active source.

| Row          | ID state           | Behaviour on selection                                           |
|--------------|--------------------|------------------------------------------------------------------|
| Any source   | Blank or populated | Proceed after fetch when [Proceed] is activated                    |
| None         | —                  | Proceed to [Game Info screen](Game-Info-Screen) without fetching |

## [Proceed] CTA

**Focusable:** Yes<br/>
**Interactive:** Yes<br/>
**Purpose:** Trigger fetch from the selected source and proceed<br/>

Active only when a source other than None is selected and the ID field for that source is not blank.

Validates the ID, fetches metadata and media from the selected source, saves the `ThirdPartyGame` link, and navigates to the [Game Info screen](Game-Info-Screen) in import mode.

When None is selected, [Proceed] navigates to the [Game Info screen](Game-Info-Screen) without fetching.

On fetch failure, displays an error in the bottom bar and returns focus to the SOURCE list.

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display fetch errors<br/>

After a fetch error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Error message>                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Behaviour

- Catalogue-supplied IDs are pre-populated and editable. If the user overwrites a catalogue-supplied ID and fetches, the new ID replaces the catalogue value in the `ThirdPartyGame` record.
- One ID per source is enforced by the domain. Editing the ID field for a source that already has a catalogue-supplied ID replaces it on fetch.
- Escape returns to the [Import Suggestion screen](Import-Suggestion-Screen) without saving any changes.

## Validation Rules

| Name | Type   | Required                              | Notes              |
|------|--------|---------------------------------------|--------------------|
| ID   | String | Yes, when a source other than None is selected | Must not be empty. |
