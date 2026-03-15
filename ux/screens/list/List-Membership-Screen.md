## Primary Purpose

Select a game to add to a user-defined list.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <List Name> – Add Game                                                      │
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
**Purpose:** Identify the current screen and the list being added to<br/>

### GAMES LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by sort title<br/>
**Purpose:** Browse all games not already in the list and select one to add<br/>

Only games not already in the list are shown.

Each row shows:
- Game title
- Publisher (shown as `—` if not set)
- Year (shown as `—` if not set)

Long titles and publisher names are truncated to fit the available column width.

The list supports alphabetical jump navigation. See [Game List Navigation](Game-List-Navigation).

Selecting a game adds it to the list and returns to the [List Detail screen](List-Detail-Screen).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>

### Behaviour

- Selecting a game adds it to the list and returns to the [List Detail screen](List-Detail-Screen).
- Escape cancels and returns to the [List Detail screen](List-Detail-Screen) without making changes.
