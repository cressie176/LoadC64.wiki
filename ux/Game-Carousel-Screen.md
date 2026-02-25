## Purpose

The Game Carousel is the primary library browsing screen.

It has two responsibilities:

- Fast browsing and direct launch
- Lightweight list management

It is controller friendly and keyboard efficient. Single character keys (0--9, A--Z) are reserved exclusively for alphabetical jump.

## Ordering and Sections

Games are ordered alphabetically within the active list using the following section model:

0--9 → A → B → ... → Z → wrap to 0--9

Section jump behaviour:

- Pressing 0--9 jumps to the first numeric title
- Pressing A--Z jumps to the first title beginning with that letter
- Page Up / Right Trigger moves to the next section
- Page Down / Left Trigger moves to the previous section

## List Model

The carousel renders a single active list. Lists are dynamic collections that games can be added to or removed from. Examples include user-curated collections or automatically generated groups.

Initial built-in lists:

- All Games (implicit; cannot be removed)
- Favourites (user curated; cannot be removed)

The top bar should clearly indicate the active list:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <List Name>                                                       [Manage]  │
├──────────────────────────────────────────────────────────────────────────────┤
```

List switching is performed via up / down arrows or controller. Games can belong to zero or more named lists. The "All Games" list is special and represents the complete library.

## Layout

The centred game is the current selection and is rendered slightly larger for emphasis. The carousel loops.

Below the carousel, a metadata strip displays:

- Title
- Publisher
- Year

This region is informational only and does not allow editing.

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Title> - <Publisher> - <Year>                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Unlaunchable Games

Unlaunchable games remain visible in lists.

Visual treatment:

- "Out of Order" overlay across the box cover
- Box cover transparency, darkening, bluring, etc

Behaviour:

- Direct launch actions are blocked
- Enter still opens Game Details
- Bottom bar displays the blocking reason when direct launch is attempted

## Direct Launch Contract

Enter always opens Game Details. Modified Enter combinations execute direct launch actions from the carousel.

| Action         | Keyboard      | Behaviour                       |
|----------------|---------------|---------------------------------| 
| Game Details   | Enter         | Opens Game Details screen       | 
| Launch Default | Ctrl + Enter  | Launch default ROM              | 
| Continue       | Shift + Enter | Launch most recent autosave     | 
| Quickstart     | Alt + Enter   | Launch Quickstart configuration |

Rules:

- If the requested launch path is unavailable, do not navigate; display a clear message in the bottom bar.

## Contextual Menu

The carousel supports lightweight list management via a contextual menu anchored to the selected game. The menu is opened using the dedicated Menu control (controller) or a non-alphabetic keyboard mechanism.

Menu content is context aware and adapts based on:

- The active list being viewed
- The selected game's membership in various lists
- Available launch options for the selected game

Example menu when viewing All:

- Add to {List Name} (for each list the game is not in)
- View Details
- Launch (if launchable)
- Quickstart (if available)
- Continue (if available)

Example menu when viewing a specific list (e.g., Favourites):

- Remove from {Current List Name}
- Add to {Other List Name} (for lists the game is not in)
- View Details
- Launch (if launchable)
- Quickstart (if available)
- Continue (if available)

Menu guidelines:

- Maximum six items
- No nested menus
- No deep configuration options
- Close returns focus to the carousel
- List management actions should use the actual list names (e.g., "Add to Favourites", "Remove from Multiplayer")

## List Membership Behaviour

Adding or removing a game from any list should provide immediate visual feedback:

- Optional short status message in the bottom bar (e.g., "Added to Favourites", "Removed from Multiplayer")

If removing a game while viewing that specific list:

- Advance selection to the next game in the current list
- If the list becomes empty, show an empty state

Empty state template:

{List Name} is empty\
Use the menu to add games from All

Examples:
- "Favourites is empty"
- "Recently Played is empty"
- "Multiplayer is empty"

Do not automatically switch to another list.

## State Model

The carousel state should include:

- active_list_id
- active_game_id

Derived state:

- can_launch
- has_autosave
- has_quickstart

List membership changes should deterministically update the active list without rebuilding unrelated UI state.


## Architectural Notes (iced)
The carousel layout should remain stable:

- Scaling transform only for selected cover
- Fixed metadata strip height
- Fixed top and bottom bars
- Overlays layered, not reflowed
