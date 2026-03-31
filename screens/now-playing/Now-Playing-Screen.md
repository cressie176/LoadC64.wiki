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
│  <Game Title> – <Publisher> – <Year> (Paused)                                │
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
│  │   Quit game                       │                                       │
│  └───────────────────────────────────┘                                       │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│  BOTTOM BAR                                                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No
**Interactive:** No
**Purpose:** Display game metadata with paused indicator

Displays the game title, publisher, year, and a "(Paused)" indicator to show VICE is paused.

### ACTIONS

**Type:** Single-selection vertical list
**Focusable:** Yes (primary focus region)
**Interactive:** Yes
**Constraints:** Only one item focused at a time
**Order:** Fixed
**Purpose:** Manage the running game session

| Action              | Behaviour                                                                           |
|---------------------|-------------------------------------------------------------------------------------|
| Resume Game         | Hide (macOS) or minimise (Linux) Load!64 and unpause VICE                           |
| Swap joystick ports | Immediately swap Port 1 and Port 2 mappings                                         |
| Swap disks          | Navigate to the [Disk Selection screen](Now-Playing-Disk-Selection-Screen)          |
| Take screenshot     | Navigate to the [Screenshot screen](Now-Playing-Screenshot-Screen)                  |
| Take snapshot       | Navigate to the [Snapshot screen](Now-Playing-Snapshot-Screen)                      |
| View controls       | Navigate to the [Controls screen](Controls-Screen)                                  |
| Quit game           | Navigate to the [Quit screen](Now-Playing-Quit-Screen)                              |

Swap disks is only shown for disk-based games, and only enabled if more than one disk is available.

When a snapshot schedule is active, "Take snapshot" is replaced by a status item:

```
│   Snapshot: every 5 mins          │
```

Selecting this item navigates to the [Snapshot screen](Now-Playing-Snapshot-Screen) to change or cancel the schedule.

### PREVIEW

**Focusable:** No
**Interactive:** No
**Purpose:** Display the gameplay screenshot for the current game

Displays the game's gameplay screenshot, or a neutral placeholder if none has been assigned. Always displayed at 4:3 aspect ratio.

### BOTTOM BAR

**Focusable:** No
**Interactive:** No
**Purpose:** Display contextual status messages based on the selected action

| Selected action     | Message                                          |
|---------------------|--------------------------------------------------|
| Resume Game         | `Resume game`                                    |
| Swap joystick ports | `Port 1: <DeviceName A>  Port 2: <DeviceName B>` |
| Swap disks          | `Current: Disk <n> of <total>`                   |
| Take screenshot     | `Take a screenshot`                              |
| Take snapshot       | `Take a snapshot`                                |
| View controls       | `View control mappings`                          |
| Quit game           | `Quit game`                                      |

After swapping joystick ports the message updates immediately to reflect the new mapping:

```
Port 1: <DeviceName B>  Port 2: <DeviceName A>
```
