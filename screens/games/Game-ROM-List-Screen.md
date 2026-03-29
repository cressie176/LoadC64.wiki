## Primary Purpose

View and manage the ROM files for a game.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – ROMs                [Add]  [Move Up]  [Move Down]  [Remove]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > 1   Disk 1          last-ninja-the-disk1.d64                         │  │
│  │   2   Disk 2          last-ninja-the-disk2.d64                         │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no ROMs have been added:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – ROMs                                                  [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Select Add to add a ROM file.                                               │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no ROMs exist, [Move Up], [Move Down], and [Remove] are not shown.

### TOP BAR

**Focusable:** [Add], [Move Up], [Move Down], and [Remove] CTAs only<br/>
**Interactive:** [Add], [Move Up], [Move Down], and [Remove] CTAs only<br/>
**Purpose:** Display the game name and provide actions to manage ROM files<br/>

[Move Up] is disabled when the first ROM is focused. [Move Down] is disabled when the last ROM is focused. [Remove] is always active when a ROM is focused.

### [Add] CTA

Navigates to the [Game ROM Edit screen](Game-ROM-Edit-Screen) with empty fields.

### [Move Up] CTA

Moves the focused ROM one position up in the list. Disabled when the first ROM is focused.

### [Move Down] CTA

Moves the focused ROM one position down in the list. Disabled when the last ROM is focused.

### [Remove] CTA

Opens a confirmation overlay before removing the focused ROM.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Remove <Label>?              │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                                |
|--------|--------------------------------------------------------------------------|
| Yes    | Remove the ROM from the list and delete the file from the game directory |
| No     | Close the overlay and return focus to the list                           |

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** User-defined; determines disk swap order during gameplay<br/>
**Purpose:** View and select ROM files for editing<br/>

Each row shows:
- Position number
- Label (e.g. `Disk 1`, `Side A`)
- Filename

Selecting a row navigates to the [Game ROM Edit screen](Game-ROM-Edit-Screen) pre-populated with its values.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after any ROM action<br/>

After adding a ROM:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Filename> added                                                            │
└──────────────────────────────────────────────────────────────────────────────┘
```

After renaming a label:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Old Label> renamed to <New Label>                                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

After changing a ROM file:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Old Filename> replaced with <New Filename>                                 │
└──────────────────────────────────────────────────────────────────────────────┘
```

After removing a ROM:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Label> removed                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```
