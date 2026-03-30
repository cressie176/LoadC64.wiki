## Primary Purpose

View and manage the games in a list.

## Secondary Purpose

- Add games to the list
- Remove games from the list

This screen is used for both user-defined lists and reserved lists (`"Untested Games"`, `"All Games"`). Reserved lists cannot be renamed or deleted, but games can be added and removed in the same way as user-defined lists.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <List Name>                                      [Add Game]  [Remove Game]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  GAMES LIST                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Atic Atac              Ultimate Play the Game  1983                  │  │
│  │   Boulder Dash II        First Star Software     1985                  │  │
│  │   Wizball                Ocean                   1987                  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  3 games                                                                     │
└──────────────────────────────────────────────────────────────────────────────┘
```

If the list is empty:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <List Name>                                      [Add Game]  [Remove Game]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Select Add Game to add games to this list.                                  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  0 games                                                                     │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Add Game] and [Remove Game] CTAs only<br/>
**Interactive:** [Add Game] and [Remove Game] CTAs only<br/>
**Purpose:** Display the list name and provide add and remove actions<br/>

[Remove Game] is disabled when the list is empty or when no game is focused in the GAMES LIST.

### GAMES LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** No<br/>
**Order:** Alphabetically by sort title<br/>
**Purpose:** Display the games in this list<br/>

Each row shows:
- Game title
- Publisher (shown as `—` if not set)
- Year (shown as `—` if not set)

Long titles and publisher names are truncated to fit the available column width.

The list supports alphabetical jump navigation. See [Game List Navigation](Game-List-Navigation).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Always display the game count, or a confirmation message after an action<br/>

Default state:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <n> games                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

After adding a game:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Game Title> added                                                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

After removing a game:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Game Title> removed                                                        │
└──────────────────────────────────────────────────────────────────────────────┘
```

### [Add Game] CTA

Navigates to the [List Membership screen](List-Membership-Screen).

### [Remove Game] CTA

Disabled when the list is empty or no game is focused. When active, opens a confirmation overlay before removing the focused game from the list.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Remove <Game Title>?         │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                                    |
|--------|------------------------------------------------------------------------------|
| Yes    | Remove the game from the list and return to the [List Detail screen](List-Detail-Screen) |
| No     | Close the overlay and return to the [List Detail screen](List-Detail-Screen)  |

Removing a game does not delete it from the library.
