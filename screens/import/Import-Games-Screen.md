## Primary Purpose

Select a ROM source path and analyse its contents.

## Main Screen Design

### Idle state

Shown on first entry, before analysis has been run.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games                                                                │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌───────────────────────────────────────┐            │  │
│  │   Path            │ _                                     │  [Browse]  │  │
│  │                   └───────────────────────────────────────┘            │  │
│  │                                                                        │  │
│  │   [Analyse]                                                            │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Analysing state

Shown while Load!64 is grouping ROMs, computing ROMSet IDs, and querying the online service.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games                                                                │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌───────────────────────────────────────┐            │  │
│  │   Path            │ /Users/me/Downloads/roms/             │  [Browse]  │  │
│  │                   └───────────────────────────────────────┘            │  │
│  │                                                                        │  │
│  │   [Analyse]                                                            │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Analysing…                                                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the current screen<br/>

## FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes (idle state only; non-interactive while analysing)<br/>
**Purpose:** Specify the ROM source path and trigger analysis<br/>

### Path

The file system path to a ROM file, ZIP file, or directory. Can be typed directly or selected via the OS file picker opened by [Browse]. Accepts all input types described in [Game Import](Game-Import).

### [Analyse] CTA

Validates the path and begins analysis. Load!64 groups ROM files, computes ROMSet IDs, queries the Load!64 online service for known matches, and identifies duplicates already present in the library. While analysis is in progress the form is non-interactive and the bottom bar displays `Analysing…`.

On completion, navigates to the [Import Analysis screen](Import-Analysis-Screen).

On error, an error message is shown in the bottom bar and the form remains active.

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display analysis progress and errors<br/>

While analysing:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Analysing…                                                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

After an analysis error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Error message>                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Behaviour

- [Analyse] is disabled while analysis is in progress.

## Validation Rules

| Name | Type   | Required | Notes                                                           |
|------|--------|----------|-----------------------------------------------------------------|
| Path | String | Yes      | Must not be empty. Must refer to an existing file or directory. |
