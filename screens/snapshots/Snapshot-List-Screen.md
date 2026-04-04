## Primary Purpose

Select a snapshot to launch a game from, or manage snapshots for a game.

## Main Screen Design

### Launch mode

Used when reached from the [Game Details screen](Game-Details-Screen).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Snapshots                                             [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  NAMES                       SNAPSHOTS                                       │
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
│  <Game Title> – Snapshots                                             [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  NAMES                       SNAPSHOTS                                       │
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

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the game and provide navigation back<br/>

### [Back] CTA

Returns to the previous screen.

### NAMES

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Quickstart pinned first; remaining names alphabetically<br/>
**Purpose:** Select a snapshot name group to view its snapshots<br/>

Each row shows a snapshot name prefix (e.g. `knight`) or `quickstart`. Selecting a row populates SNAPSHOTS with the snapshots for that name. The first name is selected by default on entry.

### Context Menu (NAMES — manage mode only)

Not available on `quickstart`.

| Action | Behaviour                                                                    |
|--------|------------------------------------------------------------------------------|
| Prune  | Opens a confirmation overlay before pruning all but the most recent snapshot in the focused name group |

Prune confirmation overlay:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Prune "<name>"?              │                          │
│                    │                              │                          │
│                    │ Keeps the most recent        │                          │
│                    │ snapshot. Deletes all older  │                          │
│                    │ snapshots with this name.    │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                                         |
|--------|-----------------------------------------------------------------------------------|
| Yes    | Delete all but the most recent snapshot in this name group; return focus to NAMES |
| No     | Close the overlay and return focus to NAMES                                       |

### SNAPSHOTS

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes<br/>
**Interactive:** Yes<br/>
**Order:** Newest first<br/>
**Purpose:** Select a specific snapshot to launch from or manage<br/>

Each row shows:
- A screenshot thumbnail, or an empty placeholder if none was captured
- The timestamp in the user's local time

In launch mode, selecting a row launches VICE from that snapshot.

In manage mode, selecting a row focuses it without taking action.

### Context Menu (SNAPSHOTS — manage mode only)

| Action | Behaviour                                                              |
|--------|------------------------------------------------------------------------|
| Delete | Opens a confirmation overlay before deleting the focused snapshot      |

Delete confirmation overlay:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete this snapshot?        │                          │
│                    │                              │                          │
│                    │ <name>                       │                          │
│                    │ <timestamp>                  │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                          |
|--------|--------------------------------------------------------------------|
| Yes    | Delete the snapshot and its screenshot; return focus to SNAPSHOTS |
| No     | Close the overlay and return focus to SNAPSHOTS                    |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after deleting or pruning<br/>

After deleting a snapshot:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Snapshot deleted                                                            │
└──────────────────────────────────────────────────────────────────────────────┘
```

After pruning:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  "<name>" pruned — <n> snapshot(s) deleted                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```
