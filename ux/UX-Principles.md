## Overview

This document defines general user experience principles and standards that apply across all Load!64 screens and interfaces.

## Documentation Notation

Throughout this documentation, the following notation conventions are used:

- **CAPITALS** - Screen names, regions, and UI annotations (e.g., CAROUSEL SCREEN, SAVE LIST)
- **&lt;angle brackets&gt;** - Placeholder text to be replaced with actual values (e.g., <List Name>, <timestamp>)
- **regular text** - Literal text that appears in the UI (e.g., Add to Favourites)
- **[Call To Action]** - A call to action. The literal text used may differ.

Examples:
- `GAME DETAILS SCREEN` - Refers to the screen itself
- `<List Name>` - Dynamic list name, e.g. "All Games", "Favourites", "Platform Games"
 - `[Manage]` - A call to action component, e.g. a button. The CTA label may be different to the CTA name, or even an icon.
- `Add to Favourites` - Exact text shown in a menu item


## Date and Time Display

All timestamps must be displayed in the user's local timezone as determined by the operating system.

- Dates should use a concise format appropriate for the locale (e.g., "12 Feb 2026" or "Feb 12, 2026").
- Times should include hours and minutes in 24-hour or 12-hour format based on system locale preferences.
- ISO 8601 UTC timestamps are stored internally but never shown to the user.


## Controller-First Design

Load!64 is designed for controller-first interaction.

- No mouse cursor is displayed in the main UI.
- All navigation and actions must be accessible via controller.
- Focus states must be clear and unambiguous.
- Only one focus region is active at any time per screen.


## Error and Status Messaging

- Error messages should be clear, actionable, and displayed in a consistent location.
- Blocking errors take priority over non-blocking warnings.
- Status information should be informative but never cluttering.
- Errors should suggest remediation paths where possible (e.g., "Use Manage to repair this game").


## Visual Hierarchy

- Primary actions should be immediately obvious.
- Secondary information should be available without cluttering the main interface.
- Preview images and metadata should support decision-making without requiring interaction.


## Navigation Consistency

- Back/Escape always returns to the previous screen or closes the current sub-view.
- Confirmation actions use A/Select consistently.
- Directional navigation (Up/Down/Left/Right) should behave predictably within each screen context.


## General Navigation

Load!64 has a consistent navigation model across all screens. The rules below apply everywhere unless a screen explicitly documents an exception.

### Lists

| Controller | Keyboard | Behaviour              |
|------------|----------|------------------------|
| D-Pad Up   | Up       | Move to previous item  |
| D-Pad Down | Down     | Move to next item      |
| A / Select | Enter    | Activate focused item  |

Lists are navigated exclusively with directional keys. Tab must never cycle through list items.

### Back / Escape

| Controller | Keyboard | Behaviour                                                      |
|------------|----------|----------------------------------------------------------------|
| Back       | Escape   | Return to previous screen, or close current overlay or sub-view |

Escape (keyboard) and Back (controller) behave identically. The navigation hierarchy forms a predictable stack — forward navigation moves down the tree, backward navigation moves up:

```
CAROUSEL SCREEN
  │
  ├─ (Enter / SELECT GAME) ────────────────> GAME DETAILS SCREEN
  │                                                │
  │                                                ├─ (Manage ACTION) ───> MANAGE GAME SCREEN
  │                                                │                             │
  │                                                │  <───── (Escape / Back) ────┘
  │  <─────────────────────── (Escape / Back) ─────┘
  │
  ├─ ([Manage] CTA) ───────────────────────> MANAGE OVERLAY (modal)
  │  <──────────────────────── (Escape / Back or action complete) ──────────────┘
  │         │
  │         └─ (Move / Copy) ──────────────> LIST PICKER SUB-VIEW
  │            <──────────────────────────── (Escape / Back or confirm) ────────┘
  │
  ├─ ([Admin] CTA) ────────────────────────> ADMIN HUB SCREEN
  │  <──────────────────────── (Escape / Back) ────────────────────────────────┘
  │
  └─ (Escape / Back) ──────────────────────> QUIT CONFIRMATION (modal)
     <──────────────────────── (No / Escape / Back) ──────────────────────────┘
           │
           └─ (Yes) ────────────────────────> EXIT APPLICATION
```

Rules:

- Escape/Back never skips screens in the navigation stack
- Overlays always close before navigating to the previous screen
- Exit confirmation appears only from the root screen (Carousel)
- Sub-views return to their parent view with focus restored

### Tab

Tab moves between focus regions (e.g., from a list to a CTA button). It never cycles through individual list items.

| Keyboard  | Behaviour                                        |
|-----------|--------------------------------------------------|
| Tab       | Move focus forward to next region or CTA         |
| Shift+Tab | Move focus backward to previous region or CTA    |

### Text Inputs

When a text input is active:

| Controller | Keyboard | Behaviour             |
|------------|----------|-----------------------|
| A / Select | Enter    | Save and return       |
| Back       | Escape   | Cancel and return     |

The bottom bar always shows: `Enter to save. Escape to cancel.`

### Keyboard Navigation

Load!64 supports keyboard input as a full alternative to controller navigation. Single character keys (0–9, A–Z) are reserved for alphabetical jump on the Game Carousel and must not be used for navigation on other screens.
