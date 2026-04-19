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
│  │   SYSTEM CONFIGURATION                                                 │  │
│  │ > General Settings                                                     │  │
│  │   Binaries                                                             │  │
│  │                                                                        │  │
│  │   GAMING CONFIGURATION                                                 │  │
│  │   Controller Families                                                  │  │
│  │   Controllers                                                          │  │
│  │   Profiles                                                             │  │
│  │   Compilations                                                         │  │
│  │                                                                        │  │
│  │   TOOLS                                                                │  │
│  │   Import Games                                                         │  │
│  │   Update Load!64 Catalogue                                             │  │
│  │   Audit                                                                │  │
│  │                                                                        │  │
│  │   DANGER ZONE                                                          │  │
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

**Type:** Single-selection vertical list with group headers<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed<br/>
**Purpose:** Navigate to administrative sub-screens or quit the application<br/>

Items are organised into four named groups. Group headers (SYSTEM CONFIGURATION, GAMING CONFIGURATION, TOOLS, DANGER ZONE) are non-selectable; directional navigation skips them. Focus wraps vertically. Returning from a sub-screen restores focus to the previously selected item.

The DANGER ZONE group contains destructive or irreversible actions. It is rendered with a distinct visual treatment (e.g. red or warning colour) to make its nature immediately obvious. The exact treatment is an implementation decision but must be applied consistently.

| Item                        | Group                | Behaviour                                                                                        |
|-----------------------------|----------------------|--------------------------------------------------------------------------------------------------|
| General Settings            | SYSTEM CONFIGURATION | Navigate to the [General Settings screen](General-Settings-Screen)                               |
| Binaries                    | SYSTEM CONFIGURATION | Navigate to the [Binary List screen](Binary-List-Screen)                                         |
| Controller Families         | GAMING CONFIGURATION | Navigate to the [Controller Family List screen](Controller-Family-List-Screen)                   |
| Controllers                 | GAMING CONFIGURATION | Navigate to the [Controller List screen](Controller-List-Screen)                                 |
| Profiles                    | GAMING CONFIGURATION | Navigate to the [Profile List screen](Profile-List-Screen)                                       |
| Compilations                | GAMING CONFIGURATION | Navigate to the [Compilation List screen](Compilation-List-Screen)                               |
| Import Games                | TOOLS                | Navigate to the [Import Games screen](Import-Games-Screen)                                       |
| Update Load!64 Catalogue    | TOOLS                | Navigate to the [Load!64 Catalogue Update screen](LoadC64-Catalogue-Update-Screen)                |
| Audit                       | TOOLS                | Navigate to the [Audit screen](Audit-Screen)                                                     |
| Quit Load!64                | DANGER ZONE          | Opens the Quit confirmation overlay                                                               |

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
