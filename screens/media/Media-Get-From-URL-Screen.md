## Primary Purpose

Add an image from a remote URL to the candidate grid on the [Cover Art screen](Media-Cover-Art-Selection-Screen) or [Screenshots screen](Media-Screenshots-Selection-Screen).

## Main Screen Design

### Cover Art

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Media > Cover Art > From URL                                 │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  URL *                                                                 │  │
│  │  ┌──────────────────────────────────────────────────────────────────┐  │  │
│  │  │ _                                                                │  │  │
│  │  └──────────────────────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │  [Download]   [Cancel]                                                 │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Screenshots

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Media > Screenshots > From URL                               │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  URL *                                                                 │  │
│  │  ┌──────────────────────────────────────────────────────────────────┐  │  │
│  │  │ _                                                                │  │  │
│  │  └──────────────────────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │  [Download]   [Cancel]                                                 │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Import mode

In import mode the breadcrumb is prefixed with `Import Games >`:

- `Import Games > <Title> > Media > Cover Art > From URL`
- `Import Games > <Title> > Media > Screenshots > From URL`

## TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the screen and the calling context<br/>

| Context     | Mode     | Title                                                           |
|-------------|----------|-----------------------------------------------------------------|
| Cover Art   | Standard | `<Game Title> > Media > Cover Art > From URL`                   |
| Cover Art   | Import   | `Import Games > <Title> > Media > Cover Art > From URL`         |
| Screenshots | Standard | `<Game Title> > Media > Screenshots > From URL`                 |
| Screenshots | Import   | `Import Games > <Title> > Media > Screenshots > From URL`       |

See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

## FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Provide a remote image URL to download and add to the candidates grid<br/>

### URL field

A text input for the remote image URL. Load!64 downloads the image and stores it in the game's media directory when [Download] is pressed.

### [Download] / [Cancel]

- [Download] downloads the image from the URL and returns to the calling screen, where the image is appended to the candidates grid and focused. If the download fails, the error is shown in the bottom bar and the screen remains open.
- [Cancel] discards any input and returns to the calling screen without adding any candidates.

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display errors when the image cannot be downloaded<br/>

After an error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Error message>                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Validation Rules

| Name | Type   | Required | Notes              |
|------|--------|----------|--------------------|
| URL  | String | Yes      | Must not be empty. |
