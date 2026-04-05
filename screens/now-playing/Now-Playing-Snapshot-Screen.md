## Primary Purpose

Take a named VICE snapshot of the current game state, with an optional recurring schedule.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  Now Playing > <Game Title> > Snapshot                                       │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Name            │ knight_                                        │   │  │
│  │                   └────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Schedule        │ —                                           \/ │   │  │
│  │                   └────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  │  [Take Snapshot]                                                       │  │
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

### FORM

**Focusable:** Yes (primary focus region)
**Interactive:** Yes
**Purpose:** Configure and take a snapshot

#### Name

A text input pre-populated with the last used name for this game session. The entered name is used as a prefix for the snapshot filename. The timestamp is appended automatically, e.g. `knight-2026-03-29-14-32-11.vsf`.

#### Schedule

A dropdown selecting an optional recurring interval. Selecting a schedule starts it immediately after [Take Snapshot] is pressed.

See [Duration Formats](Duration-Formats) for supported interval values.

| Option  | Behaviour                              |
|---------|----------------------------------------|
| —       | No schedule — single snapshot only     |
| 1 min   | Take a snapshot every minute           |
| 5 mins  | Take a snapshot every 5 minutes        |
| 10 mins | Take a snapshot every 10 minutes       |
| 30 mins | Take a snapshot every 30 minutes       |

The schedule runs until the game session ends. There is no rolling limit — all snapshots are kept.

#### [Take Snapshot]

Takes a snapshot immediately using the current name and starts the schedule if one is set. Returns to [Now Playing](Now-Playing-Screen).


### BOTTOM BAR

**Focusable:** No
**Interactive:** No
**Purpose:** Confirm snapshot saves and indicate schedule status

After taking a snapshot:

```
Snapshot saved: knight-2026-03-29-14-32-11.vsf
```

## Schedule Status on Now Playing

When a snapshot schedule is active, the "Take snapshot" entry in the [Now Playing](Now-Playing-Screen) actions list is replaced with a status item:

```
│   Snapshot: every 5 mins          │
```

Selecting this item navigates back to this screen, where the name or schedule can be changed. Selecting `—` in the Schedule dropdown and pressing [Take Snapshot] cancels the schedule.
