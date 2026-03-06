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
│  <Game Title> – <Publisher> – <Year> (Paused)                                │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ACTIONS                                     PREVIEW                         │
│  ┌───────────────────────────────────┐      ┌──────────────────────────────┐ │
│  │ > Resume Game                     │      │ Gameplay screenshot          │ │
│  │   Swap joystick ports             │      │ 4:3                          │ │
│  │   Swap disks                      │      │                              │ │
│  │   Take screenshot                 │      │                              │ │
│  │   Take snapshot                   │      │                              │ │
│  │   View controls                   │      └──────────────────────────────┘ │
│  │   Quit game                       │                                       │
│  └───────────────────────────────────┘                                       │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No
**Interactive:** No
**Purpose:** Display game metadata with paused indicator

Displays:
- Game title, publisher, and year
- "(Paused)" indicator to show VICE is paused

### ACTIONS

**Type:** Single-selection vertical list
**Focusable:** Yes (primary focus region)
**Interactive:** Yes
**Constraints:** Only one item focused at a time
**Order:** Fixed
**Purpose:** Manage the running game session

| Action              | Behaviour                                               |
|---------------------|---------------------------------------------------------|
| Resume Game         | Hide/minimise Load!64 and unpause VICE                  |
| Swap joystick ports | Immediately swap Port 1 and Port 2 mappings             |
| Swap disks          | Open Disk Picker sub-view (if multiple disks available) |
| Take screenshot     | Open Screenshot Picker sub-view                         |
| Take snapshot       | Create timestamped VICE snapshot file                   |
| View controls       | Open Controls screen overlay                            |
| Quit game           | Open confirmation dialogue                              |

### PREVIEW

**Focusable:** No
**Interactive:** No
**Purpose:** Display gameplay screenshot

The preview panel is static and never receives focus. It displays the game's gameplay screenshot or a neutral placeholder.

The preview region is always 4:3.

### BOTTOM BAR

**Focusable:** No
**Interactive:** No
**Purpose:** Display contextual status messages

Displays context-specific information based on the selected action:
- Current port/disk mappings
- Action confirmations (e.g., "Screenshot saved")
- Action descriptions

## Actions

### 1. Resume Game

Hides (MacOS) or minimises (Linux) Load!64 depends on OS, and unpauses VICE.

#### Bottom Bar (when selected)

```
Resume game
```

### 2. Swap Joystick Ports

Immediately swaps Port 1 and Port 2 mappings. No additional confirmation step.

#### Bottom Bar Behaviour

When selected, the bottom bar shows the current mapping:

```
Port 1: <DeviceName A>  Port 2: <DeviceName B>
```

After swap:

```
Port 1: <DeviceName B>  Port 2: <DeviceName A>
```

This replaces generic status messaging and makes the action self describing.

### 3. Swap Disks

Opens the Disk Picker sub view.

Enabled only if more than one disk is available or disk swapping is valid for the current game.

#### Bottom Bar Behaviour

When selected

```
Current: Disk <n> of <total>
```

### 4. Take Screenshot

Opens Screenshot Picker sub view.

Fixed capture types:

- Loading screen
- Title screen
- Gameplay

#### Bottom Bar Behaviour

When selected:

```
Take a screenshot
```

On successful capture:

```
Screenshot saved
```

### 5. Take Snapshot

Creates a VICE snapshot file. Snapshots are automatically named using a timestamp, for example:

```
snapshot-2026-02-23-19-10-32.vsf
```

This avoids the need for an on screen keyboard and keeps the screen controller friendly. The timestamp must be in the user's local time.

#### Bottom Bar Behaviour

```
Take a snapshot
```

On success:

```
Snapshot saved
```

### 6. View Controls

Opens a full width Controls screen showing:

- Current joystick mappings
- Keyboard mappings
- Port assignments

Back returns to Now Playing.

#### Bottom Bar (when selected)

```
View control mappings
```

### 7. Quit Game

Opens a confirmation view.

#### Confirm Layout

```
Quit VICE and return to Load!64?

[Cancel]   [Quit]
```

Quit closes VICE and returns to the Load!64 library screen.
Cancel returns to Now Playing.

## Sub Views

### Disk Picker

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ DISKS                                                                        │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  > Disk 1: disk-a.d64   (current)                                            │
│    Disk 2: disk-b.d64                                                        │
│    Eject disk                                                                │
│    Back                                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (sole focus region)<br/>
**Interactive:** Yes<br/>
**Order:** As defined in the game configuration (ROMs array order), followed by "Eject disk" and "Back"<br/>

Selecting a disk:

- Detaches current disk.
- Attaches selected disk.
- Returns to main list.

Some games require a save game disk. We have deliberately not added an additional menu item for this. If needed, the user can add the save game disk to the games ROMs directory, and give it a suitable label (e.g. "Save Disk") in the game configuration.

### Screenshot Picker

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ SCREENSHOT                                                                   │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  TYPES (focus)                             PREVIEW (no focus)                │
│  ┌──────────────────────────────┐          ┌──────────────────────────────┐  │
│  │ > Loading screen             │          │ Current image for selected   │  │
│  │   Title screen               │          │ type                         │  │
│  │   Gameplay                   │          │ 4:3                          │  │
│  │   Back                       │          │                              │  │
│  └──────────────────────────────┘          └──────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed (Loading screen, Title screen, Gameplay, Back)<br/>

#### Behaviour
Moving the selection updates the preview to show:
- The existing screenshot for that type, or
- A neutral “No screenshot yet” placeholder.

Pressing A:
- Captures new screenshot.
- Overwrites existing file.
- Immediately updates preview.
- Does not automatically return to Now Playing.
