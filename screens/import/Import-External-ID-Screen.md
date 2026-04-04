## Primary Purpose

Select where to import game metadata and media from.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import – External ID                                     [Proceed]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Import game metadata and media from:                                        │
│                                                                              │
│  SOURCE                                                                      │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > ○  GameBase64         243_                                           │  │
│  │   ○  MobyGames          _                                              │  │
│  │   ○  Launchbox          —                                              │  │
│  │   ○  None                                                              │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Proceed] and [Back] CTAs only<br/>
**Interactive:** [Proceed] and [Back] CTAs only<br/>
**Purpose:** Identify the current step and provide actions to proceed or go back<br/>

[Proceed] is active only when a source other than None is selected and the ID field for that source is not blank. When None is selected, [Proceed] is always active.

## SOURCE

**Type:** Single-selection vertical list (radio)<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Source alphabetic order, followed by "None"<br/>
**Purpose:** Select where to import game metadata and media from<br/>

Every supported source is always shown. Each row displays a radio indicator, the source name, and the linked ID. The ID is pre-populated from the Load!64 Catalogue where available.

The ID on a source row is editable. Navigating to a source row and pressing a character key opens the ID field for editing. The edited value is used when [Proceed] is activated. Editing an ID does not change the selection — the user must select the row to make it the active source.

| Row          | ID state           | Behaviour on selection                                           |
|--------------|--------------------|------------------------------------------------------------------|
| Any source   | Blank or populated | Proceed after fetch when [Proceed] is activated                  |
| None         | —                  | Proceed to [Game Info screen](Game-Info-Screen) without fetching |

## [Proceed] CTA

Validates the ID, fetches metadata and media from the selected source, saves the `ThirdPartyGame` link, and navigates to the [Game Info screen](Game-Info-Screen) in import mode.

When None is selected, [Proceed] navigates to the [Game Info screen](Game-Info-Screen) without fetching.

On fetch failure, displays an error in the bottom bar and returns focus to the SOURCE list.

## [Back] CTA

Returns to the [Import Suggestion screen](Import-Suggestion-Screen) without saving any changes.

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

- Load!64 Catalogue-supplied IDs are pre-populated and editable. If the user overwrites a Load!64 Catalogue-supplied ID and fetches, the new ID replaces the Load!64 Catalogue value in the `ThirdPartyGame` record.
- One ID per source is enforced by the domain. Editing the ID field for a source that already has a Load!64 Catalogue-supplied ID replaces it on fetch.

## Validation Rules

| Name | Type   | Required                                      | Notes              |
|------|--------|-----------------------------------------------|--------------------|
| ID   | String | Yes, when a source other than None is selected | Must not be empty. |
