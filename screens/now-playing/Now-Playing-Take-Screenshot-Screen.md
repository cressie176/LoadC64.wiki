## Primary Purpose

Capture a screenshot of the current game state and save it to the game's media directory.

## Screen States

The screenshot screen has two states: **Capture** and **Review**.

### Capture State

Entered on navigation from [Now Playing](Now-Playing-Screen). VICE is paused. A screenshot of the current frame is captured immediately on entry.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  Now Playing > <Game Title> > Take Screenshot                                │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Capturing…                                                                  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│  BOTTOM BAR                                                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

Once captured, the screen transitions immediately to the Review state.

### Review State

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  Now Playing > <Game Title> > Take Screenshot                                │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                 PREVIEW                                │
│  ┌───────────────────────────────┐    ┌───────────────────────────────────┐  │
│  │                               │    │                                   │  │
│  │  Base filename                │    │                                   │  │
│  │  ┌─────────────────────────┐  │    │                                   │  │
│  │  │ knight                  │  │    │                                   │  │
│  │  └─────────────────────────┘  │    │                                   │  │
│  │                               │    └───────────────────────────────────┘  │
│  │  [Save]   [Discard]           │                                           │
│  └───────────────────────────────┘                                           │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│  BOTTOM BAR                                                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No
**Interactive:** No
**Purpose:** Identify the game and current screen

### PREVIEW

**Focusable:** No
**Interactive:** No
**Purpose:** Display the captured screenshot for review before saving

Displays the screenshot just captured. Always shown at 4:3 aspect ratio.

### FORM

**Focusable:** Yes (primary focus region)
**Interactive:** Yes
**Purpose:** Name and save the screenshot

#### Base filename

A text input pre-populated with a name derived from the game title, e.g. `knight`. The timestamp and `.png` extension are appended automatically on save — e.g. `knight-2026-03-30-09-15-44.png` — and are not shown in the input. Multiple screenshots sharing the same base filename are grouped together in the media directory.

The user may edit the name freely. The name must be non-empty and must not contain path separators or characters invalid on the host filesystem.

#### [Save]

Saves the captured screenshot to the game's media directory using the base filename and current timestamp. Returns to [Now Playing](Now-Playing-Screen).

If a file with the same name already exists in the media directory, a confirmation overlay is shown:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ File already exists          │                          │
│                    │                              │                          │
│                    │ <filename>.png               │                          │
│                    │                              │                          │
│                    │   > Overwrite                │                          │
│                    │     Rename                   │                          │
│                    │     Discard                  │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option    | Behaviour                                                                        |
|-----------|----------------------------------------------------------------------------------|
| Overwrite | Replace the existing file, return to [Now Playing](Now-Playing-Screen)           |
| Rename    | Close the overlay and return focus to the Base filename input                    |
| Discard   | Discard the captured screenshot, return to [Now Playing](Now-Playing-Screen)     |

#### [Discard]

Discards the captured screenshot without saving. Returns to [Now Playing](Now-Playing-Screen).

### BOTTOM BAR

**Focusable:** No
**Interactive:** No
**Purpose:** Display status messages

After a successful save:

```
├──────────────────────────────────────────────────────────────────────────────┤
│  BOTTOM BAR                                                                  │
│  Screenshot saved: <filename>.png                                            │
└──────────────────────────────────────────────────────────────────────────────┘
```

After a save error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│  BOTTOM BAR                                                                  │
│  Failed to save screenshot: <reason>                                         │
└──────────────────────────────────────────────────────────────────────────────┘
```
