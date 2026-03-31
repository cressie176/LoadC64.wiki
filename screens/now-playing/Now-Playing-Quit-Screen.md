## Primary Purpose

Confirm before quitting the current game session and returning to Load!64.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  <Game Title> – Quit                                                         │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CONFIRMATION                                                                │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  Quit VICE and return to Load!64?                                      │  │
│  │                                                                        │  │
│  │ > No                                                                   │  │
│  │   Yes                                                                  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│  BOTTOM BAR                                                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No
**Interactive:** No
**Purpose:** Identify the game and current screen

### CONFIRMATION

**Type:** Single-selection vertical list
**Focusable:** Yes (primary focus region)
**Interactive:** Yes
**Default selection:** No
**Purpose:** Confirm or cancel quitting the game session

| Option | Behaviour                                                         |
|--------|-------------------------------------------------------------------|
| No     | Return to [Now Playing](Now-Playing-Screen). VICE remains paused. |
| Yes    | Close VICE and return to the Load!64 library screen.              |

No is the default selection to prevent accidental quits.

### BOTTOM BAR

**Focusable:** No
**Interactive:** No
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.
