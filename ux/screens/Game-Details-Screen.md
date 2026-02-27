## Primary Purpose

Configure game settings to optimise the carousel experience.

## Secondary Purpose

- Setup save states for quick carousel launches
- Manage screenshots for visual appeal across screens
- Configure or review controller mappings
- Expose asset or configuration issues
- Display game metadata and play statistics
- Launch games directly when needed

This screen is not the fastest path to play. Direct launch shortcuts are available from the carousel for Quickstart, Load ROM, and Continue.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – <Publisher> – <Year>                                [Manage] │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                       PREVIEW                          │
│  ┌───────────────────────────────┐          ┌──────────────────────────────┐ │
│  │ > Quickstart                  │          │ Dynamic 4:3 preview          │ │
│  │   Load ROM                    │          │                              │ │
│  │   Autosaves (<n>)             │          │                              │ │
│  │   Manual Saves (<m>)          │          │                              │ │
│  │   View Controls               │          │                              │ │
│  └───────────────────────────────┘          └──────────────────────────────┘ │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

Layout is structurally stable across states. Only the LIST region changes when navigating into save lists or controls.

### TOP BAR

**Focusable:** Manage button only
**Interactive:** Manage button only
**Purpose:** Display game metadata and provide access to game management

Displays:
- Game title, publisher, and year
- Manage button (routes to Game Management screen)

The header contains no focusable elements except the Manage action.

### LIST

**Type:** Single-selection vertical list
**Focusable:** Yes (primary focus region)
**Interactive:** Yes
**Constraints:** Only one item focused at a time; unavailable items remain visible but disabled
**Purpose:** Select launch options and access game features

| Action              | Behaviour                         |
|---------------------|-----------------------------------|
| Quickstart          | Launch immediately                |
| Load ROM            | Launch immediately                |
| Autosaves (<n>)     | Open Autosave picker sub-view     |
| Manual Saves (<m>)  | Open Manual Save picker sub-view  |
| View Controls       | Open Controls overlay             |

Unavailable options display "None available" as secondary text.

### PREVIEW

**Focusable:** No
**Interactive:** No
**Purpose:** Display visual preview of selected option

The preview region is always 4:3 (800x600 native, scaled as required).

Preview is driven by the currently highlighted list item:
- Quickstart → latest quickstart save screenshot (fallback to loading screen if none)
- Load ROM → loading-screen image
- Save entry → selected save screenshot
- Corrupt save → neutral "Save unavailable" panel
- View Controls → loading screen image or last preview

### BOTTOM BAR

**Focusable:** No
**Interactive:** No
**Purpose:** Display stats or error messages (mutually exclusive)

The bottom bar is the single source of truth for all warnings and errors.

Priority order:
1. If the highlighted item has an error → show that message
2. Else if the game has a blocking issue → show that
3. Else → show stats

No inline error text appears in the list.

Examples:
- Normal: `Last played: 12 Feb 2026   Play count: 37   Total time: 14h 22m`
- Error: `ROM file not found. Launch disabled. Use Manage to repair this game.`

## Top Bar (Header)

Displays:

- Game title
- Year and publisher for disambiguation
- Manage action (routes to Game Management screen)

The header contains no focusable elements except the Manage action.

## Main Row - LIST Panel

Primary interactive region.

### Structure

Vertical list:

- Quickstart
- Load ROM
- Autosaves
- Manual Saves
- View Controls

Only one item is focused at a time.

### Behaviour

Confirm on:

- **Quickstart**
  Launch immediately.

- **Load ROM**
  Launch immediately.

- **Autosaves**
  Open Autosave picker sub-view.

- **Manual Saves**
  Open Manual Save picker sub-view.

- **View Controls**
  Open Controls overlay.

If a category has no entries:

- Item remains visible.
- Item is disabled.
- Secondary text displays "None available".

If the ROM is missing:

- Load ROM is disabled.
- Inline warning is displayed in bottom bar.
- Manage action routes to Game Management.

## Main Row - PREVIEW Panel

The preview region is always 4:3 (800x600 native, scaled as required).

Preview is driven by the currently highlighted list item:

- **Quickstart** → latest quickstart save screenshot (fallback to loading screen if none)
- **Load ROM** → loading-screen image
- **Save entry** → selected save screenshot
- **Corrupt save** → neutral "Save unavailable" panel
- **View Controls** → loading screen image or last preview

Preview is never focusable.

## Save Picker Sub-View

Used for Autosaves and Manual Saves.

This replaces the LIST panel region.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ SAVE LIST (focus)                         PREVIEW                            │
│  ┌───────────────────────────────┐          ┌──────────────────────────────┐ │
│  │ > 2026-02-23 19:10  Autosave  │          │ Screenshot of highlighted    │ │
│  │   2026-02-23 18:55  Autosave  │          │ save                         │ │
│  │   Back to Main                │          │                              │ │
│  └───────────────────────────────┘          └──────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Structure

Vertical list sorted newest first.

Each entry displays:

- Timestamp
- Optional label
- Source badge (e.g. Autosave 5m, Manual)
- Thumbnail on the right if generated by Load!64
- Placeholder image if no thumbnail exists

### Behaviour

- Confirm launches selected save state.
- Back returns to Game Details screen with previous focus restored.
- Incompatible or broken states remain visible but disabled, with reason shown in bottom bar.

No deletion or editing actions are available here.

## Controls Screen

Selecting View Controls replaces the main row with a full-width controls sheet.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ CONTROLS (focus region)                                                      │
│                                                                              │
│  Controls – Player 1                                                         │
│                                                                              │
│   Fire            -> A                                                       │
│   Jump            -> B                                                       │
│   Start           -> Start                                                   │
│   Move Up         -> LS Up                                                   │
│   Move Down       -> LS Down                                                 │
│                                                                              │
│ [Back]                                                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

Displays:

- Active profile set
- Player 1 device name
- Control mapping summary

Navigation:

- Back returns to main Game Details view.

This panel must never block launching.

## Bottom Bar

The bottom bar is the single source of truth for all warnings and errors.

Priority order:

1. If the highlighted item has an error → show that message.
2. Else if the game has a blocking issue → show that.
3. Else → show stats.

No inline error text appears in the list.

### Example - Normal State

When no issues are present:

```
Last played: 12 Feb 2026   Play count: 37   Total time: 14h 22m
```

### Example - ROM Missing

```
ROM file not found. Launch disabled. Use Manage to repair this game.
```

### Example - Corrupt Save Highlighted

```
This save is corrupt or incomplete and cannot be launched.
```

### Example - Non-blocking Issue

```
Screenshot not available for this save.
```

Errors override stats.

## Navigation Contract

On entry:

- Focus is placed on the first enabled Start Option.
- Preview panel is not focused.

Controller behaviour:

- **Up and Down**
  Move within current vertical list.

- **A / Select**
  Activate focused item.

- **Back / Escape**
  Exit sub-view or return to carousel.

- **Manage**
  Navigate to Game Management screen.

No pointer interaction is supported.

Only one focus region is active at any time.

## Validation and Determinism

Before rendering the screen:

- Validate ROM presence.
- Enumerate save states.
- Resolve active profile set.
- Resolve Player 1 device mapping.

If launched via carousel shortcut:

- The same validation must occur.
- Blocking errors must prevent launch and route to this screen or Manage.

## Displayed Metadata

Recommended but optional:

- Last played timestamp (see [UX Principles](UX-Principles.md#date-and-time-display) for display format).
- Last launch method.
- Play count.
- Total time played.

This provides continuity without adding interaction complexity.

## Non-Goals

This screen does not:

- Edit controller mappings.
- Edit global VICE arguments.
- Delete save states.
- Perform deep configuration.

These actions belong in Manage or other dedicated screens.
