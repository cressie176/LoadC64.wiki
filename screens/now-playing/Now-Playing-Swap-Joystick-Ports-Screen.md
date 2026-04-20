## Primary Purpose

Display the current joystick port assignments and allow the user to swap them during an active game session.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Now Playing > <Game Title> > Swap Joystick Ports                    [Back]  │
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
│  [Swap]                                                                      │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the game and current screen, and provide navigation back to Now Playing<br/>

### PORTS

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display the current joystick port assignments<br/>

A read-only two-column table showing the current device assigned to each port. The table is not interactive; the user navigates to [Swap] to act.

### [Swap]

Swaps the Port 1 and Port 2 assignments and updates the PORTS table in place. The screen remains open; the user must press [Back] to return to [Now Playing](Now-Playing-Screen).

### [Back]

A nav link in the top bar. Returns to [Now Playing](Now-Playing-Screen) with no change to port assignments (or with any swap already applied).

## Navigation

This screen has two focusable regions: the [Swap] button in the content area, and the [Back] CTA in the top bar.

Focus lands on [Swap] on entry.

Escape returns to [Now Playing](Now-Playing-Screen) with no change to port assignments (or with any swap already applied).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens.<br/>
