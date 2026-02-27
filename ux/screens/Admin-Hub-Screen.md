## Primary Purpose

Provide access to Load!64 configuration screens.

## Secondary Purpose

- To initiate the audit process

The Admin Hub is reached from the [Admin] CTA in the Game Carousel top bar. It is the sole entry point for all administrative functions. Game-level list membership (add, remove, move, copy) is handled by the Manage overlay on the Game Carousel Screen and does not belong here.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Administration                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌───────────────────────────────┐                                           │
│  │ > General Settings            │                                           │
│  │   Controllers                 │                                           │
│  │   Lists                       │                                           │
│  │   Profiles                    │                                           │
│  │   Audit                       │                                           │
│  └───────────────────────────────┘                                           │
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
**Purpose:** Navigate to administrative sub-screens<br/>

| Item              | Behaviour                                    |
|-------------------|----------------------------------------------|
| General Settings  | Navigate to General Settings screen          |
| Controllers       | Navigate to Controller configuration screen  |
| Profiles          | Navigate to Profile management screen        |
| Lists             | Navigate to List administration screen       |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Reserved for status or error messages<br/>

## Navigation

| Controller  | Keyboard | Behaviour                                     |
|-------------|----------|-----------------------------------------------|
| D-Pad Up    | Up       | Move to previous item                         |
| D-Pad Down  | Down     | Move to next item                             |
| A / Select  | Enter    | Activate focused item                         |
| Back        | Escape   | Return to Game Carousel                       |

Back/Escape always returns to the Game Carousel without side effects.
