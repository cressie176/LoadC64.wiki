## Primary Purpose

Select a disk to mount, or eject the current disk, during an active game session.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Now Playing > <Game Title> > Swap Disks                             [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  DISKS                                                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │   Label          Filename              Current                         │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │ > Disk 1         turrican2-1.d64       Yes                             │  │
│  │   Disk 2         turrican2-2.d64                                       │  │
│  │   Other…                                                               │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the game and provide navigation back<br/>

### [Back] CTA

Returns to the [Now Playing screen](Now-Playing-Screen).

### DISKS

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** As defined in the game configuration (ROMs array order), followed by "Other…"<br/>
**Purpose:** Switch to a different disk<br/>

| Item           | Behaviour                                                                                      |
|----------------|------------------------------------------------------------------------------------------------|
| Disk n: <name> | Detach the current disk, attach the selected disk, return to [Now Playing](Now-Playing-Screen) |
| Other…         | Open the OS file picker to select a disk image from anywhere on the filesystem                 |

The currently mounted disk is marked with `(current)`. Selecting it has no effect and returns to [Now Playing](Now-Playing-Screen).

The file picker defaults to the game's `disks/` directory. The user may navigate elsewhere on the filesystem. After confirming, the selected disk is mounted and the screen returns to [Now Playing](Now-Playing-Screen). If the picker is cancelled, the screen returns to the disk list with no change.

Blank disk images must be created outside of Load!64 and placed in the game's `disks/` directory before use.

Some games require a save game disk. If needed, place the save disk image in the game's `disks/` directory and select it via "Other…".

### Context Menu

Only available on the currently mounted disk (the row marked `(current)`).

| Action | Behaviour                                                                          |
|--------|------------------------------------------------------------------------------------|
| Eject  | Detach the current disk without mounting another and return to [Now Playing](Now-Playing-Screen) |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display the current disk status<br/>

Default state:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Current: Disk <n> of <total>                                                │
└──────────────────────────────────────────────────────────────────────────────┘
```

After switching disks:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Disk <n> mounted                                                            │
└──────────────────────────────────────────────────────────────────────────────┘
```

After mounting a disk via the file picker:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Filename> mounted                                                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

After ejecting:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Disk ejected                                                                │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Future Considerations

**Multi-tape games** — Multi-tape C64 games are rare and generally have disk equivalents. Tape swapping would require a different mechanism to disk swapping and is not supported. If a game is detected as having multiple tapes, a tape selection screen could be introduced at that point.

**Create disk** — The ability to create a blank disk image from within Load!64 is not currently supported. A [Create Disk] CTA in the top bar is the intended location for this feature when added.
