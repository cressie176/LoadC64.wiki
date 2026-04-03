## Primary Purpose

Select a game to add to a user-defined compilation.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Compilation Name> – Add Game                                               │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  GAMES LIST                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Bomb Jack              Elite Systems    1986                         │  │
│  │   Commando               Elite Systems    1985                         │  │
│  │   Green Beret            Imagine          1986                         │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the current screen and the compilation being added to<br/>

### GAMES LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by sort title<br/>
**Purpose:** Browse all games not already in the compilation and select one to add<br/>

Only games not already in the compilation are shown.

Each row shows:
- Game title
- Publisher (shown as `—` if not set)
- Year (shown as `—` if not set)

Long titles and publisher names are truncated to fit the available column width.

The list supports alphabetical jump navigation. See [Game List Navigation](User-Experience#game-list-navigation).

Selecting a game adds it to the compilation and returns to the [Compilation Details screen](Compilation-Details-Screen).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>

### Behaviour

- Selecting a game adds it to the compilation and returns to the [Compilation Details screen](Compilation-Details-Screen).
- Escape cancels and returns to the [Compilation Details screen](Compilation-Details-Screen) without making changes.
