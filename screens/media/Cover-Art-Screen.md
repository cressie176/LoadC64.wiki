## Primary Purpose

Assign a cover art image to a game by selecting from candidates or adding new ones.

## Main Screen Design

### Standard mode

Reached from the [Game Management screen](Game-Management-Screen).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Cover Art                                            [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────────┐ │ ┌──────────────┐  ┌──────────────┐  ┌─────────────┐  │
│  │                  │ │ │              │  │              │  │             │  │
│  │                  │ │ │              │  │              │  │   [Add]     │  │
│  │                  │ │ │              │  │              │  │             │  │
│  │                  │ │ └──────────────┘  └──────────────┘  └─────────────┘  │
│  │                  │ │                                                      │
│  └──────────────────┘ │                                                      │
│  Cover Art            │                                                      │
│                                                                              │
│  [Fetch]   [Save]   [Cancel]                                                 │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Import mode

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Cover Art                                  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────────┐ │ ┌──────────────┐  ┌──────────────┐  ┌─────────────┐  │
│  │                  │ │ │              │  │              │  │             │  │
│  │                  │ │ │              │  │              │  │   [Add]     │  │
│  │                  │ │ │              │  │              │  │             │  │
│  │                  │ │ └──────────────┘  └──────────────┘  └─────────────┘  │
│  │                  │ │                                                      │
│  └──────────────────┘ │                                                      │
│  Cover Art            │                                                      │
│                                                                              │
│  [Fetch]   [Save]   [Cancel]                                                 │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### No candidates

When no candidates have been added and no fetch has been performed, the right panel is empty and [Add] is shown alone:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  ┌──────────────────┐ │ ┌─────────────┐                                      │
│  │                  │ │ │             │                                      │
│  │                  │ │ │   [Add]     │                                      │
│  │                  │ │ │             │                                      │
│  │                  │ │ └─────────────┘                                      │
│  │                  │ │                                                      │
│  └──────────────────┘ │                                                      │
│  Cover Art            │                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the game and provide a back action<br/>

- In standard mode the title is `<Game Title> > Cover Art`.
- In import mode the title is `Import Games > <Title> > Cover Art`.
- See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

### [Back] CTA

In standard mode, returns to the [Game Management screen](Game-Management-Screen).

In import mode, returns to the [Game Details Edit screen](Game-Details-Edit-Screen).

## Left Panel — Cover Art

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Show the currently assigned cover art image<br/>

A vertical panel on the left side of the screen, separated from the candidates by a vertical divider. Displays the image currently saved to the `cover_thumbnail` slot at the same size as the candidate thumbnails. Labelled **Cover Art** beneath the image. If no image is assigned, the panel is empty.

The left panel shows a preview of the currently selected candidate. When the user selects a candidate (by pressing Enter or clicking), the left panel updates immediately to show that image. On [Save] the previewed image becomes the permanent assignment; on [Cancel] the left panel reverts to the previously saved image.

## Right Panel — Candidates

**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Show candidate images to assign to the cover art slot<br/>

A 3-column grid of thumbnail images to the right of the divider. Candidates fill the grid left-to-right, top-to-bottom. Only cells with an actual candidate image are shown — there are no empty placeholder cells. The [Add] cell appears immediately after the last candidate and always remains last.

The grid holds a maximum of 8 candidate images. Once 8 candidates are present, [Add] is shown but disabled.

Focusing a thumbnail highlights it. The focused thumbnail does not automatically become the selected image — [Save] commits the choice.

Thumbnails are displayed at the `cover_thumbnail` aspect ratio. See [Media](Media) for expected dimensions.

Regardless of the source image dimensions, Load!64 resizes the selected image to fit the expected slot dimensions on save.

### Context Menu

Only available on candidate thumbnails (not the [Add] cell). Opens a menu overlay:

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
| Remove | Removes the candidate from the grid. No confirmation required. Focus moves to the next candidate in the grid; if the removed candidate was the last, focus moves to the new last candidate; if the grid is now empty, focus moves to [Add]. |

### [Add]

Opens a choice overlay:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Add image                    │                          │
│                    │                              │                          │
│                    │   > From file                │                          │
│                    │     From URL                 │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

- **From file** — opens the OS file picker. Multiple files may be selected at once; each selected file is added to the candidates grid.
- **From URL** — navigates to the [Media Add screen](Media-Add-Screen) in URL mode.

## [Fetch]

Opens a context menu listing the catalogues currently linked to this game:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Fetch from                   │                          │
│                    │                              │                          │
│                    │   > GameBase64               │                          │
│                    │     MobyGames                │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

Selecting a catalogue fetches cover art from that catalogue and adds the results to the candidates grid. The fetch uses the Pattern B async operation (see [User Experience](User-Experience)). While fetching, the bottom bar shows a progress message.

If no catalogues are linked to the game, [Fetch] is disabled. When [Fetch] is focused, the bottom bar shows:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  No catalogues linked. Add a catalogue link to enable fetch.                 │
└──────────────────────────────────────────────────────────────────────────────┘
```

While fetching:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Fetching from <Catalogue Name>…                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

After a fetch error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Could not fetch from <Catalogue Name>. Check the ID and try again.          │
└──────────────────────────────────────────────────────────────────────────────┘
```

## [Save] / [Cancel]

- [Save] assigns the currently selected candidate to the `cover_thumbnail` slot. If no candidate has been selected, the slot is unchanged. Returns to the previous screen.
- [Cancel] discards any candidate additions or removals and returns to the previous screen without changing the slot.

In import mode, [Save] navigates to the [Screenshots screen](Screenshots-Screen).

## Navigation

The screen has two focus regions: the **Candidates** panel and the **Actions** row ([Fetch] / [Save] / [Cancel]). Tab cycles between them and the [Back] CTA in the top bar.

**Tab order:** Candidates → Actions → [Back] → Candidates

### Candidates panel

| Input                    | Behaviour                                          |
|--------------------------|----------------------------------------------------|
| Up / Down / Left / Right | Move focus between candidate thumbnails            |
| Enter                    | Select the focused candidate (updates left panel)  |
| Tab                      | Move focus to the Actions row                      |

### Actions row

| Input       | Behaviour                                    |
|-------------|----------------------------------------------|
| Left / Right | Move focus between [Fetch], [Save], [Cancel] |
| Enter        | Activate the focused action                  |
| Tab          | Move focus to the [Back] CTA in the top bar  |

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display fetch progress, errors, and hints<br/>
