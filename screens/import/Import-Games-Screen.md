## Primary Purpose

Select a ROM source path and discover its contents.

## Main Screen Design

### Idle state

Shown on first entry, before discovery has been run.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games                                                        [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌───────────────────────────────────────┐            │  │
│  │  Path             │ _                                     │  [Browse]  │  │
│  │                   └───────────────────────────────────────┘            │  │
│  │                                                                        │  │
│  │  [Discover]                                                            │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Discovering state

Shown while LoadC64 is grouping ROMs, computing ROMSet IDs, and looking up the LoadC64 Catalogue. The bottom bar shows incremental scanning progress, updating as each ROM is hashed.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games                                                        [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌───────────────────────────────────────┐            │  │
│  │   Path            │ /Users/me/Downloads/roms/             │  [Browse]  │  │
│  │                   └───────────────────────────────────────┘            │  │
│  │                                                                        │  │
│  │   [Discover]                                                           │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Scanning ROMs… <n> of <total>                                               │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the current screen<br/>

### [Back] CTA

Returns to the previous screen.

## FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes (idle state only; non-interactive while discovering)<br/>
**Purpose:** Specify the ROM source path and trigger discovery<br/>

### Path

The file system path to a ROM file, ZIP file, or directory. Can be typed directly or selected via the OS file picker opened by [Browse]. Accepts all input types described in [Game Import](Game-Import).

### [Discover] CTA

Validates the path and begins discovery. LoadC64 groups ROM files, computes ROMSet IDs, looks up the LoadC64 Catalogue for known matches, and identifies duplicates already present in the library. While discovery is in progress the form is non-interactive and the bottom bar displays `Discovering…`.

On completion, navigates to the [Import Discovery screen](Import-Discovery-Screen).

On error, an error message is shown in the bottom bar and the form remains active.

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display discovery progress and errors<br/>

While discovering:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Scanning ROMs… <n> of <total>                                               │
└──────────────────────────────────────────────────────────────────────────────┘
```

The progress message updates incrementally as each ROM is hashed. When the source contains very few ROMs or hashing completes quickly, the message may not be visible before the screen transitions.

After an discovery error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Error message>                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Behaviour

- [Discover] is disabled while discovery is in progress.
- While discovery is in progress the screen is fully non-interactive. Escape is non-functional; discovery runs to completion before any navigation is possible.

## Validation Rules

| Name | Type   | Required | Notes                                                           |
|------|--------|----------|-----------------------------------------------------------------|
| Path | String | Yes      | Must not be empty. Must refer to an existing file or directory. |
