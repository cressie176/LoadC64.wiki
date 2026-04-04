## Primary Purpose

Prevent the user from continuing to use Load!64 while VICE is already running.

## Secondary Purpose

- Manage the running game session without exiting VICE
- Swap joystick ports and disks
- Capture screenshots and snapshots
- View control mappings
- Quit the game session

The Now Playing screen is an in-session overlay displayed after launching VICE. While this screen has focus:

- VICE is paused
- All interaction is handled by Load!64

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – <Publisher> – <Year> (Paused)                        [Quit]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ACTIONS                                     PREVIEW                         │
│  ┌───────────────────────────────────┐      ┌─────────────────────────────┐  │
│  │ > Resume Game                     │      │                             │  │
│  │   Swap joystick ports             │      │                             │  │
│  │   Swap disks                      │      │                             │  │
│  │   Take screenshot                 │      │                             │  │
│  │   Take snapshot                   │      └─────────────────────────────┘  │
│  │   View controls                   │                                       │
│  └───────────────────────────────────┘                                       │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Quit] CTA only<br/>
**Interactive:** [Quit] CTA only<br/>
**Purpose:** Display game metadata with paused indicator and provide the quit action<br/>

Displays the game title, publisher, year, and a "(Paused)" indicator to show VICE is paused.

### [Quit] CTA

Opens a confirmation overlay before quitting the game session.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Quit game?                   │                          │
│                    │                              │                          │
│                    │ VICE will close and you will │                          │
│                    │ return to Load!64.           │                          │
│                    │                              │                          │
│                    │   > No                       │                          │
│                    │     Yes                      │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                                 |
|--------|---------------------------------------------------------------------------|
| No     | Close the overlay and return focus to the ACTIONS list                    |
| Yes    | Close VICE and return to the [Game Carousel screen](Game-Carousel-Screen) |

No is the default selection to prevent accidental quits.

### ACTIONS

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Constraints:** Only one item focused at a time<br/>
**Order:** Fixed<br/>
**Purpose:** Manage the running game session<br/>

| Action              | Behaviour                                                                           |
|---------------------|-------------------------------------------------------------------------------------|
| Resume Game         | Hide (macOS) or minimise (Linux) Load!64 and unpause VICE                           |
| Swap joystick ports | Immediately swap Port 1 and Port 2 mappings                                         |
| Swap disks          | Navigate to the [Disk Selection screen](Now-Playing-Disk-Selection-Screen)          |
| Take screenshot     | Navigate to the [Screenshot screen](Now-Playing-Screenshot-Screen)                  |
| Take snapshot       | Navigate to the [Snapshot screen](Now-Playing-Snapshot-Screen)                      |
| View controls       | Navigate to the [Controls screen](Controls-Screen)                                  |

Swap disks is only shown for disk-based games, and only enabled if more than one disk is available.

When a snapshot schedule is active, "Take snapshot" is replaced by a status item:

```
│   Snapshot: every 5 mins          │
```

Selecting this item navigates to the [Snapshot screen](Now-Playing-Snapshot-Screen) to change or cancel the schedule.

### PREVIEW

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display the gameplay screenshot for the current game<br/>

Displays the game's gameplay screenshot, or a neutral placeholder if none has been assigned. Always displayed at 4:3 aspect ratio.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display contextual status messages based on the selected action<br/>

| Selected action     | Message                                          |
|---------------------|--------------------------------------------------|
| Resume Game         | `Resume game`                                    |
| Swap joystick ports | `Port 1: <DeviceName A>  Port 2: <DeviceName B>` |
| Swap disks          | `Current: Disk <n> of <total>`                   |
| Take screenshot     | `Take a screenshot`                              |
| Take snapshot       | `Take a snapshot`                                |
| View controls       | `View control mappings`                          |

After swapping joystick ports the message updates immediately to reflect the new mapping:

```
Port 1: <DeviceName B>  Port 2: <DeviceName A>
```
