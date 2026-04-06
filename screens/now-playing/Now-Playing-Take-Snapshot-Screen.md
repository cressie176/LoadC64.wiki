## Primary Purpose

Take a named VICE snapshot of the current game state and save it to the game's snapshot directory.

## Screen States

The snapshot screen has two states: **Capture** and **Review**.

### Capture State

Entered on navigation from [Now Playing](Now-Playing-Screen). VICE is paused. A snapshot and a screenshot thumbnail are captured immediately on entry. The screen is fully non-interactive during this state — no input is accepted. Because the capture is instantaneous, the screen always transitions to Review before any user input can be processed.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  Now Playing > <Game Title> > Take Snapshot                                  │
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
│  Now Playing > <Game Title> > Take Snapshot                                  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                 PREVIEW                                │
│  ┌───────────────────────────────┐    ┌───────────────────────────────────┐  │
│  │                               │    │                                   │  │
│  │  Name                         │    │                                   │  │
│  │  ┌─────────────────────────┐  │    │                                   │  │
│  │  │ _                       │  │    │                                   │  │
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
**Purpose:** Display a screenshot thumbnail captured at the same moment as the snapshot

Displays the screenshot captured alongside the snapshot. Always shown at 4:3 aspect ratio.

### FORM

**Focusable:** Yes (primary focus region)
**Interactive:** Yes
**Purpose:** Name and save the snapshot

#### Name

A text input pre-populated with a suggested name, e.g. `Gameplay`. On save, the name is normalised to lowercase and saved as `<name>-<timestamp>.vsf`, e.g. `gameplay-2026-03-29-14-32-11.vsf`. The timestamp is appended automatically and cannot be edited.

The user may edit the name freely. The name must be non-empty and must not contain path separators or characters invalid on the host filesystem.

#### [Save]

Saves the captured snapshot to the game's snapshot directory. Returns to [Now Playing](Now-Playing-Screen).

Because the timestamp is appended to the filename, collisions are unlikely. If a file with the same name already exists, a confirmation overlay is shown:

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

| Option    | Behaviour                                                                    |
|-----------|------------------------------------------------------------------------------|
| Overwrite | Replace the existing file, return to [Now Playing](Now-Playing-Screen)       |
| Rename    | Close the overlay and return focus to the Name input                         |
| Discard   | Discard the captured snapshot, return to [Now Playing](Now-Playing-Screen)   |

#### [Discard]

Discards the captured snapshot without saving. Returns to [Now Playing](Now-Playing-Screen).

### BOTTOM BAR

**Focusable:** No
**Interactive:** No
**Purpose:** Display status messages

After a successful save:

```
├──────────────────────────────────────────────────────────────────────────────┤
│  BOTTOM BAR                                                                  │
│  Snapshot saved: gameplay-2026-03-29-14-32-11.vsf                            │
└──────────────────────────────────────────────────────────────────────────────┘
```

After a save error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│  BOTTOM BAR                                                                  │
│  Failed to save snapshot: <reason>                                           │
└──────────────────────────────────────────────────────────────────────────────┘
```
