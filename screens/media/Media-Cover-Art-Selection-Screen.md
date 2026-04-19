## Primary Purpose

Assign a cover art image to a game by selecting from candidates or adding new ones.

## Main Screen Design

### Standard mode

Reached from the [Game Management screen](Game-Management-Screen).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Media > Cover Art                                    [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────────┐ │ ┌──────────────┐  ┌──────────────┐  ┌─────────────┐  │
│  │                  │ │ │              │  │              │  │             │  │
│  │                  │ │ │              │  │              │  │             │  │
│  │                  │ │ │              │  │              │  │             │  │
│  │                  │ │ └──────────────┘  └──────────────┘  └─────────────┘  │
│  │                  │ │                                                      │
│  └──────────────────┘ │                                                      │
│       Cover Art       │                                                      │
│                       │                                                      │
│                       │ [Get Media]  [Save]  [Cancel]                        │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Import mode

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Media > Cover Art                          [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────────┐ │ ┌──────────────┐  ┌──────────────┐  ┌─────────────┐  │
│  │                  │ │ │              │  │              │  │             │  │
│  │                  │ │ │              │  │              │  │             │  │
│  │                  │ │ │              │  │              │  │             │  │
│  │                  │ │ └──────────────┘  └──────────────┘  └─────────────┘  │
│  │                  │ │                                                      │
│  └──────────────────┘ │                                                      │
│       Cover Art       │                                                      │
│                       │                                                      │
│                       │ [Get Media]  [Save]  [Cancel]                        │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### No candidates

When no candidates have been added, the right panel is empty:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  ┌──────────────────┐ │                                                      │
│  │                  │ │                                                      │
│  │                  │ │                                                      │
│  │                  │ │                                                      │
│  │                  │ │                                                      │
│  │                  │ │                                                      │
│  └──────────────────┘ │                                                      │
│       Cover Art       │                                                      │
│                       │                                                      │
│                       │ [Get Media]  [Save]  [Cancel]                        │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the game and provide a back action<br/>

- In standard mode the title is `<Game Title> > Media > Cover Art`.
- In import mode the title is `Import Games > <Title> > Media > Cover Art`.
- See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

### [Back] CTA

In standard mode, returns to the [Game Management screen](Game-Management-Screen).

In import mode, returns to the [Game Details Edit screen](Game-Details-Edit-Screen).

## Left Panel — Cover Art

**Focusable:** Yes (when a cover art image is assigned)<br/>
**Interactive:** Yes (context menu available when a cover art image is assigned)<br/>
**Purpose:** Show the currently assigned cover art image<br/>

A vertical panel on the left side of the screen, separated from the candidates by a vertical divider. Displays the image currently saved to the `cover_thumbnail` slot at the same size as the candidate thumbnails. Labelled **Cover Art** beneath the image. If no image is assigned, the panel is empty.

The left panel shows a preview of the currently selected candidate. When the user selects a candidate (by pressing Enter or clicking), the left panel updates immediately to show that image. On [Save] the previewed image becomes the permanent assignment; on [Cancel] the left panel reverts to the previously saved image.

### Context Menu

Only available on the cover art image (when one is assigned). Opens a menu overlay:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        ┌──────────────────────┐                              │
│                        │                      │                              │
│                        │   > Delete cover art │                              │
│                        │                      │                              │
│                        └──────────────────────┘                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Action           | Behaviour                                                              |
|------------------|------------------------------------------------------------------------|
| Delete cover art | Opens a confirmation overlay before clearing the cover art assignment. |

Confirmation overlay:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete cover art?            │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                      |
|--------|----------------------------------------------------------------|
| Yes    | Clears the cover art assignment. The left panel becomes empty. |
| No     | Closes the overlay. The cover art assignment is unchanged.     |

## Right Panel — Candidates

**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Show candidate images to assign to the cover art slot<br/>

A 3-column grid of thumbnail images to the right of the divider. Candidates fill the grid left-to-right, top-to-bottom. Only cells with an actual candidate image are shown — there are no empty placeholder cells.

The grid holds a maximum of 8 candidate images.

Focusing a thumbnail highlights it. The focused thumbnail does not automatically become the selected image — [Save] commits the choice.

Thumbnails are displayed at the `cover_thumbnail` aspect ratio. See [Media](Media) for expected dimensions.

Regardless of the source image dimensions, LoadC64 resizes the selected image to fit the expected slot dimensions on save.

### Context Menu

Only available on candidate thumbnails. Opens a menu overlay:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                              ┌──────────────┐                                │
│                              │              │                                │
│                              │   > Remove   │                                │
│                              │              │                                │
│                              └──────────────┘                                │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Action | Behaviour                                                                                                                                                                   |
|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Remove | Removes the candidate from the grid. No confirmation required. Focus moves to the next candidate in the grid; if the removed candidate was the last, focus moves to the new last candidate; if the grid is now empty, focus remains in the candidates panel. |

## [Get Media]

Located in the actions row, left-aligned to the start of the candidates column. Opens a choice overlay:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Get media                    │                          │
│                    │                              │                          │
│                    │   > From catalogue           │                          │
│                    │     From URL                 │                          │
│                    │     From file                │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option          | Behaviour                                                                                          |
|-----------------|----------------------------------------------------------------------------------------------------|
| From catalogue  | Navigates to the [Get from Catalogue screen](Catalogue-Get-Entry-Screen) in the Cover Art flow.     |
| From URL        | Navigates to the [Get from URL screen](Media-Get-From-URL-Screen) in the Cover Art context.              |
| From file       | Navigates to the [Get from File screen](Media-Get-From-File-Screen) in the Cover Art context.            |

[Get Media] is disabled when 8 candidates are already present.

## [Save] / [Cancel]

- [Save] assigns the currently selected candidate to the `cover_thumbnail` slot. If no candidate has been selected, the slot is unchanged. Returns to the previous screen.
- [Cancel] discards any candidate additions or removals and returns to the previous screen without changing the slot.

In import mode, [Save] navigates to the [Screenshots screen](Media-Screenshots-Selection-Screen).

## Navigation

**Focus regions and Tab order:** Cover Art → Candidates → Actions → TOP BAR → Cover Art

| Region     | Entry focus                                                    |
|------------|----------------------------------------------------------------|
| Cover Art  | the cover art image (only when an image is assigned)           |
| Candidates | first candidate thumbnail                                      |
| Actions    | [Get Media] (leftmost button)                                  |
| TOP BAR    | leftmost CTA                                                   |

When no cover art image is assigned, the Cover Art panel is skipped in the Tab order.

### Cover Art

| Input  | Behaviour                  |
|--------|----------------------------|
| Enter  | Open the context menu      |

### Candidates

| Input                    | Behaviour                                         |
|--------------------------|---------------------------------------------------|
| Up / Down / Left / Right | Move focus between candidate thumbnails           |
| Enter                    | Select the focused candidate (updates left panel) |

### Actions

| Input        | Behaviour                                        |
|--------------|--------------------------------------------------|
| Left / Right | Move focus between [Get Media], [Save], [Cancel] |
| Enter        | Activate the focused action                      |

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>
