## Primary Purpose

Select a disk to mount, or eject the current disk, during an active game session.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  <Game Title> – Disks                                               [Eject]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  DISKS                                                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Disk 1: disk-a.d64   (current)                                       │  │
│  │   Disk 2: disk-b.d64                                                   │  │
│  │   Other…                                                               │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│  BOTTOM BAR                                                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Eject] CTA only
**Interactive:** [Eject] CTA only
**Purpose:** Identify the game and provide the eject action

#### [Eject]

Detaches the current disk without mounting another and returns to [Now Playing](Now-Playing-Screen).

### DISKS

**Type:** Single-selection vertical list
**Focusable:** Yes (primary focus region)
**Interactive:** Yes
**Order:** As defined in the game configuration (ROMs array order), followed by "Other…"
**Purpose:** Switch to a different disk

| Item           | Behaviour                                                                                      |
|----------------|------------------------------------------------------------------------------------------------|
| Disk n: <name> | Detach the current disk, attach the selected disk, return to [Now Playing](Now-Playing-Screen) |
| Other…         | Open the OS file picker to select a disk image from anywhere on the filesystem                 |

The currently mounted disk is marked with `(current)`. Selecting it has no effect and returns to [Now Playing](Now-Playing-Screen).

The file picker defaults to the game's `disks/` directory. The user may navigate elsewhere on the filesystem. After confirming, the selected disk is mounted and the screen returns to [Now Playing](Now-Playing-Screen). If the picker is cancelled, the screen returns to the disk list with no change.

Blank disk images must be created outside of Load!64 and placed in the game's `disks/` directory before use.

Some games require a save game disk. If needed, place the save disk image in the game's `disks/` directory and select it via "Other…".

### BOTTOM BAR

**Focusable:** No
**Interactive:** No
**Purpose:** Display the current disk status

```
Current: Disk <n> of <total>
```

After switching disks:

```
Disk <n> mounted
```

After mounting a disk via the file picker:

```
<filename> mounted
```

After ejecting:

```
Disk ejected
```

## Future Considerations

**Multi-tape games** — Multi-tape C64 games are rare and generally have disk equivalents. Tape swapping would require a different mechanism to disk swapping and is not supported. If a game is detected as having multiple tapes, a tape selection screen could be introduced at that point.

**Create disk** — The ability to create a blank disk image from within Load!64 is not currently supported. A [Create Disk] CTA in the top bar is the intended location for this feature when added.
