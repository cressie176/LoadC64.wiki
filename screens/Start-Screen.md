## Primary Purpose

Select a game list to browse on the Game Carousel.

## Secondary Purpose

- Access application administration
- Exit Load!64

This is the entry screen for Load!64. It is the first screen shown on launch and the screen returned to when the user navigates back from the Game Carousel.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│                                                             [Admin]  [Exit]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Untested Games          5 games                                      │  │
│  │   All Games               142 games                                    │  │
│  │   Favourites              12 games                                     │  │
│  │   Multiplayer             8 games                                      │  │
│  │   Platform Games          23 games                                     │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Admin] and [Exit] CTAs only<br/>
**Interactive:** [Admin] and [Exit] CTAs only<br/>
**Purpose:** Identify the application and provide access to administration and exit<br/>

### [Admin] CTA

Navigates to the [Admin Hub screen](Admin-Hub-Screen).

### [Exit] CTA

Opens the Exit confirmation overlay.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Quit Load!64?                │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                      |
|--------|------------------------------------------------|
| Yes    | Exit the application                           |
| No     | Close the overlay and return to the list       |

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Untested Games first, then All Games, then user-defined lists alphabetically<br/>
**Purpose:** Select a list to browse on the Game Carousel<br/>

Each row shows:
- List name
- Game count (e.g. `142 games`, `1 game`, `0 games`)

Selecting a list navigates to the [Game Carousel screen](Game-Carousel-Screen) with that list active, restoring the last known position in that list if available.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>

### Behaviour

- Back/Escape from this screen opens the Exit confirmation overlay. There is no parent screen to return to.
