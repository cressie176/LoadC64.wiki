## Primary Purpose

Take a named VICE snapshot of the current game state.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  Now Playing > <Game Title> > Take Snapshot                                  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌────────────────────────────────────────────────┐   │  │
│  │   Name            │ knight_                                        │   │  │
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
**Purpose:** Name and take a snapshot

#### Name

A text input pre-populated with the last used name for this game session. The entered name is used as a prefix for the snapshot filename. The timestamp is appended automatically, e.g. `knight-2026-03-29-14-32-11.vsf`.

#### [Take Snapshot]

Takes a snapshot immediately using the current name. Returns to [Now Playing](Now-Playing-Screen).

### BOTTOM BAR

**Focusable:** No
**Interactive:** No
**Purpose:** Confirm snapshot saves

After taking a snapshot:

```
├──────────────────────────────────────────────────────────────────────────────┤
│  BOTTOM BAR                                                                  │
│  Snapshot saved: knight-2026-03-29-14-32-11.vsf                              │
└──────────────────────────────────────────────────────────────────────────────┘
```
