# Admin Hub Screen (Revised)

## Primary Purpose

Provide the primary navigation entry point for Load!64 administrative configuration domains.

## Secondary Purpose

-   Provide access to the Audit screen, from which audit processes maybe initiated.

The Admin Hub is reached from the `Admin` CTA in the Game Carousel top bar. It serves as the primary navigation entry point for administrative functions. Game-level list membership actions (add, remove, move, copy) are handled by the Manage overlay on the Game Carousel screen and are explicitly out of scope for this screen.

This screen performs no state mutation. It is strictly navigational.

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
│  │   Controller Families         │                                           │
│  │   Controllers                 │                                           │
│  │   Profiles                    │                                           │
│  │   Lists                       │                                           │
│  │   Audit                       │                                           │
│  └───────────────────────────────┘                                           │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Regions

### TOP BAR

Focusable: No<br/>
Interactive: No<br/>
Purpose: Identify the current screen context only.<br/>

### LIST

Type: Single-selection vertical list<br/>
Focusable: Yes (primary focus region)<br/>
Interactive: Yes<br/>
Order: Fixed (General Settings, Controller Families, Controllers, Profiles, Lists, Audit)<br/>
Purpose: Navigate to administrative sub-screens.<br/>

Focus wraps vertically. Returning from a sub-screen restores focus to the previously selected item.
  
| Item                | Behaviour                                            |
|---------------------|------------------------------------------------------|
| General Settings    | Navigate to General Settings screen                  |
| Controller Families | Navigate to Controller Families configuration screen |
| Controllers         | Navigate to Controller configuration screen          |
| Profiles            | Navigate to Profile management screen                |
| Lists               | Navigate to List administration screen               |
| Audit               | Navigate to Audit screen                             |

### BOTTOM BAR

Focusable: No<br/>
Interactive: No<br/>
Purpose: Structural consistency with other primary screens only. No controls are present on this screen.<br/>
