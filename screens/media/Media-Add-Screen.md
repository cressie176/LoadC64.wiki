## Primary Purpose

Add an image from a local file or remote URL to the candidate grid on the [Media List screen](Media-List-Screen).

## Main Screen Design

### File mode

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Media > <Slot Name> > Add                                    │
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

### URL mode

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Media > <Slot Name> > Add                                    │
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

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the screen and the source type<br/>

Both file mode and URL mode use `<Game Title> > Media > <Slot Name> > Add`.

### FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Choose a source type and provide the file path or URL for the image to add<br/>

#### File field

Shown when `File` is selected. The path to a local image file. Can be typed directly or selected via the OS file picker opened by `[Browse]`. Accepts JPEG and PNG files.

Load!64 copies the selected file into the game's media directory. The source file is not modified or moved.

#### URL field

A text input for the remote image URL. Load!64 downloads the image and stores it in the game's media directory when `[Download]` is pressed.

### [Select] / [Download] / [Cancel]

- [Select] loads the image from the file system and returns to the [Media List screen](Media-List-Screen), where the image is appended to the candidate grid and focused. If loading fails, the error is shown in the bottom bar and the screen remains open.
- [Download] downloads the image from the URL and returns to the [Media List screen](Media-List-Screen), where the image is appended to the candidate grid and focused. If the download fails, the error is shown in the bottom bar and the screen remains open. 
- [Cancel] discards any input and returns to the [Media List screen](Media-List-Screen).

### BOTTOM BAR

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

| Name | Type   | Required | Notes                              |
|------|--------|----------|------------------------------------|
| File | String | Yes      | Required when Source is File       |
| URL  | String | Yes      | Required when Source is URL        |
