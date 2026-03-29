## Primary Purpose

Select a save state to launch a game from, or manage saves for a game.

## Main Screen Design

### Launch mode

Used when reached from the [Game Details screen](Game-Details-Screen).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Saves                                                        │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  NAMES                       SAVES                                           │
│  ┌──────────────────────┐    ┌───────────────────────────────────────────┐   │
│  │   quickstart         │    │ > ┌────────────┐  29 Mar 2026 14:32       │   │
│  │ > knight             │    │   │            │                          │   │
│  │   serf               │    │   │            │                          │   │
│  │                      │    │   └────────────┘                          │   │
│  │                      │    │   ┌────────────┐  29 Mar 2026 09:11       │   │
│  │                      │    │   │            │                          │   │
│  │                      │    │   │            │                          │   │
│  │                      │    │   └────────────┘                          │   │
│  └──────────────────────┘    └───────────────────────────────────────────┘   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Manage mode

Used when reached from the [Game Management screen](Game-Management-Screen).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Saves                                     [Prune]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  NAMES                       SAVES                                           │
│  ┌──────────────────────┐    ┌───────────────────────────────────────────┐   │
│  │   quickstart         │    │ > ┌────────────┐  29 Mar 2026 14:32       │   │
│  │ > knight             │    │   │            │                          │   │
│  │   serf               │    │   │            │                          │   │
│  │                      │    │   └────────────┘                          │   │
│  │                      │    │   ┌────────────┐  29 Mar 2026 09:11       │   │
│  │                      │    │   │            │                          │   │
│  │                      │    │   │            │                          │   │
│  │                      │    │   └────────────┘                          │   │
│  └──────────────────────┘    └───────────────────────────────────────────┘   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Prune] and [Delete] CTAs only (manage mode)<br/>
**Interactive:** [Prune] and [Delete] CTAs only (manage mode)<br/>
**Purpose:** Identify the game and, in manage mode, provide save management actions<br/>

In manage mode, [Delete] is shown whenever a save row in SAVES is focused. [Prune] is shown whenever a name row in NAMES is focused, except for `quickstart`.

### NAMES

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Quickstart pinned first; remaining names alphabetically<br/>
**Purpose:** Select a save name group to view its saves<br/>

Each row shows a save name prefix (e.g. `knight`) or `quickstart`. Selecting a row populates SAVES with the saves for that name. The first name is selected by default on entry.

### SAVES

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes<br/>
**Interactive:** Yes<br/>
**Order:** Newest first<br/>
**Purpose:** Select a specific save to launch from or manage<br/>

Each row shows:
- A screenshot thumbnail, or an empty placeholder if none was captured
- The timestamp in the user's local time

In launch mode, selecting a row launches VICE from that snapshot.

In manage mode, selecting a row focuses it and makes [Delete] available in the top bar.

### [Delete] CTA

Manage mode only. Shown when a save row in SAVES is focused. Opens a confirmation overlay before deleting the focused save.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete this save?            │                          │
│                    │                              │                          │
│                    │ <name>                       │                          │
│                    │ <timestamp>                  │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                      |
|--------|----------------------------------------------------------------|
| Yes    | Delete the save and its screenshot; return focus to SAVES      |
| No     | Close the overlay and return focus to SAVES                    |

### [Prune] CTA

Manage mode only. Shown when a name row in NAMES is focused, except for `quickstart`. Opens a confirmation overlay before pruning all but the most recent save in the focused name group.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Prune "<name>"?              │                          │
│                    │                              │                          │
│                    │ Keeps the most recent save.  │                          │
│                    │ Deletes all older saves with │                          │
│                    │ this name.                   │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                                       |
|--------|---------------------------------------------------------------------------------|
| Yes    | Delete all but the most recent save in this name group; return focus to NAMES   |
| No     | Close the overlay and return focus to NAMES                                     |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after deleting or pruning<br/>

After deleting a save:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Save deleted                                                                │
└──────────────────────────────────────────────────────────────────────────────┘
```

After pruning:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  "<name>" pruned — <n> save(s) deleted                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```
