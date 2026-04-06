## Primary Purpose

Capture a screenshot of the current game state and save it to the game's media directory.

## Secondary Purpose

- Optionally apply the screenshot to one or more of the game's media slots (Loading Screen, Title Screen, or Gameplay Screen).

## Screen States

The screenshot screen has two states: **Capture** and **Review**.

### Capture State

Entered on navigation from [Now Playing](Now-Playing-Screen). VICE is paused. A screenshot of the current frame is captured immediately on entry. The screen is fully non-interactive during this state — no input is accepted. Because the capture is instantaneous, the screen always transitions to Review before any user input can be processed.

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
│  │  Name                         │    │                                   │  │
│  │  ┌─────────────────────────┐  │    │                                   │  │
│  │  │ _                       │  │    │                                   │  │
│  │  └─────────────────────────┘  │    │                                   │  │
│  │                               │    │                                   │  │
│  │  Set as                       │    │                                   │  │
│  │  [ ] Loading Screen           │    │                                   │  │
│  │  [ ] Title Screen             │    │                                   │  │
│  │  [ ] Gameplay Screen          │    └───────────────────────────────────┘  │
│  │                               │                                           │
│  │  [Save]   [Discard]           │                                           │
│  └───────────────────────────────┘                                           │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│  BOTTOM BAR                                                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the game and current screen<br/>

### PREVIEW

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display the captured screenshot for review before saving<br/>

Displays the screenshot just captured. Always shown at 4:3 aspect ratio.

### FORM

**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Name the screenshot, optionally assign it to media slots, and save or discard<br/>

#### Name

A text input pre-populated with a suggested name, e.g. `Gameplay Screen`. On save, the name is normalised to lowercase and saved as `<name>.png`, e.g. `gameplay.png`.

The user may edit the name freely. The name must be non-empty and must not contain path separators or characters invalid on the host filesystem.

#### Apply as media

A group of three independent checkboxes, all unchecked by default:

- `[ ] Loading Screen`
- `[ ] Title Screen`
- `[ ] Gameplay Screen`

Each checkbox may be toggled independently. Any combination is valid, including none. The Cover slot is never shown here — screenshots are not suitable for cover art.

The user may navigate between the Name field and the checkboxes using directional keys. The checkboxes are part of the primary FORM focus region.

#### [Save]

Saves the captured screenshot to the game's media directory. For each checked media slot, also assigns the saved screenshot file to that slot, replacing any existing assignment.

If a file with the same name already exists in the media directory, a confirmation overlay is shown:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ File already exists          │                          │
│                    │                              │                          │
│                    │ <filename>                   │                          │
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
| Rename    | Close the overlay and return focus to the Name input                             |
| Discard   | Discard the captured screenshot, return to [Now Playing](Now-Playing-Screen)     |

Media slot assignments (from the checkboxes) are applied regardless of whether the file was overwritten or is new. Choosing Discard abandons both the screenshot file and any media slot assignments.

Returns to [Now Playing](Now-Playing-Screen) on success.

#### [Discard]

Discards the captured screenshot without saving. No media slots are updated. Returns to [Now Playing](Now-Playing-Screen).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display status messages<br/>

After a successful save:

```
├──────────────────────────────────────────────────────────────────────────────┤
│  BOTTOM BAR                                                                  │
│  Screenshot saved: gameplay.png                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

After a save error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│  BOTTOM BAR                                                                  │
│  Failed to save screenshot: <reason>                                         │
└──────────────────────────────────────────────────────────────────────────────┘
```
