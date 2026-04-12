## Primary Purpose

Add an image from a local file to the candidate grid on the [Cover Art screen](Media-Cover-Art-Selection-Screen) or [Screenshots screen](Media-Screenshots-Selection-Screen).

## Main Screen Design

### Cover Art

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Media > Cover Art > From File                                │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  File *                                                                │  │
│  │  ┌──────────────────────────────────────────────┐                      │  │
│  │  │ _                                            │  [Browse]            │  │
│  │  └──────────────────────────────────────────────┘                      │  │
│  │                                                                        │  │
│  │  [Select]   [Cancel]                                                   │  │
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
│  <Game Title> > Media > Screenshots > From File                              │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  File *                                                                │  │
│  │  ┌──────────────────────────────────────────────┐                      │  │
│  │  │ _                                            │  [Browse]            │  │
│  │  └──────────────────────────────────────────────┘                      │  │
│  │                                                                        │  │
│  │  [Select]   [Cancel]                                                   │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Import mode

In import mode the breadcrumb is prefixed with `Import Games >`:

- `Import Games > <Title> > Media > Cover Art > From File`
- `Import Games > <Title> > Media > Screenshots > From File`

## TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the screen and the calling context<br/>

| Context     | Mode     | Title                                                           |
|-------------|----------|-----------------------------------------------------------------|
| Cover Art   | Standard | `<Game Title> > Media > Cover Art > From File`                  |
| Cover Art   | Import   | `Import Games > <Title> > Media > Cover Art > From File`        |
| Screenshots | Standard | `<Game Title> > Media > Screenshots > From File`                |
| Screenshots | Import   | `Import Games > <Title> > Media > Screenshots > From File`      |

See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

## FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Choose a local image file to add to the candidates grid<br/>

### File field

The path to a local image file. Can be typed directly or selected via the OS file picker opened by [Browse]. Accepts JPEG and PNG files. Multiple files may be selected at once via [Browse]; each selected file is added to the candidates grid.

Load!64 copies the selected file into the game's media directory. The source file is not modified or moved.

### [Select] / [Cancel]

- [Select] loads the image from the file system and returns to the calling screen, where the image is appended to the candidates grid and focused. If loading fails, the error is shown in the bottom bar and the screen remains open.
- [Cancel] discards any input and returns to the calling screen without adding any candidates.

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display errors when the image cannot be loaded<br/>

After an error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Error message>                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Validation Rules

| Name | Type   | Required | Notes                        |
|------|--------|----------|------------------------------|
| File | String | Yes      | Must not be empty.           |
