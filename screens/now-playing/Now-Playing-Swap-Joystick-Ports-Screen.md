## Primary Purpose

Display the current joystick port assignments and allow the user to swap them during an active game session.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Now Playing > <Game Title> > Swap Joystick Ports                            │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  PORTS                                                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │   Port    Joystick                                                     │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │   Port 1  <DeviceName A>                                               │  │
│  │   Port 2  <DeviceName B>                                               │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [Swap]  [Cancel]                                                            │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the game and current screen<br/>

### PORTS

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display the current joystick port assignments<br/>

A read-only two-column table showing the current device assigned to each port. The table is not interactive; the user navigates to [Swap] or [Cancel] to act.

### [Swap]

Swaps the Port 1 and Port 2 assignments and returns to [Now Playing](Now-Playing-Screen). The bottom bar on that screen updates immediately to reflect the new assignments.

### [Cancel]

Returns to [Now Playing](Now-Playing-Screen) with no change.

## Navigation

This screen has one focus region: the [Swap] and [Cancel] buttons. The top bar has no CTAs and is not a focus region. Tab has no effect.

Focus lands on [Swap] on entry.

Escape behaves as [Cancel]: returns to [Now Playing](Now-Playing-Screen) with no change.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. Swap outcome is reflected in the bottom bar on the [Now Playing screen](Now-Playing-Screen) after returning.<br/>
