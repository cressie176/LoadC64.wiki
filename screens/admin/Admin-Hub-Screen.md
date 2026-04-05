## Primary Purpose

Provide the primary navigation entry point for Load!64 administrative configuration.

## Secondary Purpose

- Provide access to the Audit screen
- Quit the application

The Admin Hub is reached from the [Admin] CTA on the Game Carousel. This screen performs no state mutation. It is strictly navigational.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Admin                                                               [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > General Settings                                                     │  │
│  │   Binaries                                                             │  │
│  │   Controller Families                                                  │  │
│  │   Controllers                                                          │  │
│  │   Profiles                                                             │  │
│  │   Compilations                                                         │  │
│  │   Import Games                                                         │  │
│  │   Audit                                                                │  │
│  │   Quit Load!64                                                         │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the current screen and provide navigation back to the carousel<br/>

### [Back] CTA

Returns to the [Game Carousel screen](Game-Carousel-Screen).

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed<br/>
**Purpose:** Navigate to administrative sub-screens or quit the application<br/>

Focus wraps vertically. Returning from a sub-screen restores focus to the previously selected item.

| Item                | Behaviour                                                                          |
|---------------------|------------------------------------------------------------------------------------|
| General Settings    | Navigate to the [General Settings screen](General-Settings-Screen)                 |
| Binaries            | Navigate to the [Binary List screen](Binary-List-Screen)                           |
| Controller Families | Navigate to the [Controller Family List screen](Controller-Family-List-Screen)     |
| Controllers         | Navigate to the [Controller List screen](Controller-List-Screen)                   |
| Profiles            | Navigate to the [Profile List screen](Profile-List-Screen)                         |
| Compilations        | Navigate to the [Compilation List screen](Compilation-List-Screen)                 |
| Import Games        | Navigate to the [Import Games screen](Import-Games-Screen)                         |
| Audit               | Navigate to the [Audit screen](Audit-Screen)                                       |
| Quit Load!64        | Opens the Quit confirmation overlay                                                |

### Quit Load!64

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

| Option | Behaviour                                          |
|--------|----------------------------------------------------|
| Yes    | Exit the application                               |
| No     | Close the overlay and return focus to the list     |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>
