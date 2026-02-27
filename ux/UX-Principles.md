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


## Keyboard Navigation

Load!64 supports keyboard input as an alternative to controller navigation, following these principles:

### Tab Key Behavior

Tab moves between focus areas and calls to action, but does NOT change list item selection.

- **Tab**: Move focus forward between regions (e.g., from list to button, from button to another region)
- **Shift+Tab**: Move focus backward between regions
- **Arrow Keys**: Navigate within a focused region (e.g., up/down through list items)

Example flow on Game Details screen:
1. Tab moves from the launch options list to the Manage button
2. Tab again moves to the next focus region (if any)
3. Arrow keys change which launch option is selected within the list

Tab should NEVER cycle through individual list items. Lists are navigated exclusively with arrow keys.

### Escape / Back Button Behavior

Escape (keyboard) and Back (controller) must behave identically and consistently:

- **Overlays and sub-views**: Close the overlay or return to the parent view
- **Screens**: Navigate backward through the screen journey
- **Root screen**: Prompt for exit confirmation

The navigation hierarchy forms a predictable stack. Forward navigation moves down the tree, backward navigation (Escape/Back) moves up:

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

- Escape/Back NEVER skips screens in the navigation stack
- Overlays always close before navigating to previous screen
- Exit confirmation appears only from the root screen (Carousel)
- Sub-views (e.g., save picker) return to their parent view with focus restored
