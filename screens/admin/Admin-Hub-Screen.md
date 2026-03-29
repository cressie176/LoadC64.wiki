## Primary Purpose

Provide the primary navigation entry point for Load!64 administrative configuration.

## Secondary Purpose

- Provide access to the Audit screen

The Admin Hub is reached from the [Admin] CTA on the Start screen. This screen performs no state mutation. It is strictly navigational.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Administration                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > General Settings                                                     │  │
│  │   Controller Families                                                  │  │
│  │   Controllers                                                          │  │
│  │   Profiles                                                             │  │
│  │   Lists                                                                │  │
│  │   Import Games                                                         │  │
│  │   Audit                                                                │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the current screen<br/>

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed<br/>
**Purpose:** Navigate to administrative sub-screens<br/>

Focus wraps vertically. Returning from a sub-screen restores focus to the previously selected item.

| Item                | Behaviour                                                                          |
|---------------------|------------------------------------------------------------------------------------|
| General Settings    | Navigate to the [General Settings screen](General-Settings-Screen)                 |
| Controller Families | Navigate to the [Controller Family List screen](Controller-Family-List-Screen)     |
| Controllers         | Navigate to the [Controller List screen](Controller-List-Screen)                   |
| Profiles            | Navigate to the [Profile List screen](Profile-List-Screen)                         |
| Lists               | Navigate to the [List List screen](List-List-Screen)                               |
| Import Games        | Navigate to the [Import Games screen](Import-Games-Screen)                         |
| Audit               | Navigate to the Audit screen                                                       |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>
