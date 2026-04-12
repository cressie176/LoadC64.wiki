## Primary Purpose

Select an image for a media slot from candidates or a local/remote source.

## Main Screen Design

### Simple edit mode

Used when reached from the [Media Slots screen](Media-Slots-Screen).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Media > <Slot Name>                                          │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────┐ │ ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │                │ │ │              │  │              │  │               │  │
│  │    Current     │ │ │              │  │              │  │     [Get Media]     │  │
│  │                │ │ │              │  │              │  │               │  │
│  └────────────────┘ │ └──────────────┘  └──────────────┘  └───────────────┘  │
│       Current       │                                                        │
│                                                                              │
│  [Save]   [Cancel]                                                           │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

The example above shows 2 candidates. [Get Media] follows immediately after the last candidate with no empty cells in between.

### Import mode

Used when reached from the import flow.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import > <Title> > <Slot Name> > <Catalogue Name>:<Catalogue Entry ID>      │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────┐ │ ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │                │ │ │              │  │              │  │               │  │
│  │    Current     │ │ │              │  │              │  │     [Get Media]     │  │
│  │                │ │ │              │  │              │  │               │  │
│  └────────────────┘ │ └──────────────┘  └──────────────┘  └───────────────┘  │
│       Current       │                                                        │
│                                                                              │
│  [Save]   [Cancel]                                                           │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### At maximum (8 candidates)

When 8 candidates are present, [Get Media] is shown but disabled.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  ┌────────────────┐ │ ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │                │ │ │              │  │              │  │               │  │
│  │    Current     │ │ │              │  │              │  │               │  │
│  │                │ │ │              │  │              │  │               │  │
│  └────────────────┘ │ └──────────────┘  └──────────────┘  └───────────────┘  │
│       Current       │ ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│                     │ │              │  │              │  │               │  │
│                     │ │              │  │              │  │               │  │
│                     │ │              │  │              │  │               │  │
│                     │ └──────────────┘  └──────────────┘  └───────────────┘  │
│                     │ ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│                     │ │              │  │              │  │               │  │
│                     │ │              │  │              │  │  [Get Media] (max)  │  │
│                     │ │              │  │              │  │               │  │
│                     │ └──────────────┘  └──────────────┘  └───────────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the slot being edited and, in import mode, the current step and source<br/>

- In standard mode the title is `<Game Title> > Media > <Slot Name>`.
- In import mode the title is `Import > <Title> > <Slot Name> > <Catalogue Name>: <Catalogue Entry ID>`.
- `<Slot Name>` is one of: `Cover Thumbnail`, `Loading Screen`, `Title Screen`, `Gameplay Screen`.
- See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

### CURRENT

The leftmost panel shows the image currently assigned to this slot at the same size as the candidate thumbnails, separated from the candidates by a vertical divider. If no image is assigned, the panel is empty.

### CANDIDATES

A 3-column grid of thumbnail images to the right of the divider. Each thumbnail represents a candidate image — either fetched from the third party catalogue in import mode, or added via [Get Media]. Thumbnails are displayed at the aspect ratio for this slot — see [Media](Media).

Candidates fill the grid left-to-right, top-to-bottom. Only cells with an actual candidate image are shown — there are no empty placeholder cells. The [Get Media] cell appears immediately after the last candidate. A newly added image is inserted before [Get Media], which always remains last.

The grid holds a maximum of 8 candidate images. Once 8 candidates are present, [Get Media] is shown but disabled.

Focusing a thumbnail highlights it. The focused thumbnail does not automatically become the selected image — [Save] commits the choice.

Regardless of the source image dimensions, Load!64 will resize the selected image to fit the expected dimensions for this slot on save. See [Media](Media) for expected dimensions per slot.

Selecting an `Unknown` (uncategorised) image from the third party catalogue and saving records the user's assignment of that image to this slot.

### Context Menu

Only available on candidate thumbnails (not the current image or the [Get Media] cell). Opens a menu overlay:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                              ┌──────────────┐                                │
│                              │              │                                │
│                              │   > Remove   │                                │
│                              │              │                                │
│                              └──────────────┘                                │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Action | Behaviour                                                            |
|--------|----------------------------------------------------------------------|
| Remove | Removes the candidate from the grid. No confirmation required.       |

### [Get Media]

Opens a choice overlay:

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

| Option          | Behaviour                                                                                    |
|-----------------|----------------------------------------------------------------------------------------------|
| From catalogue  | Navigates to the [Get from Catalogue screen](Get-From-Catalogue-Screen) for this slot.       |
| From URL        | Navigates to the [Get from URL screen](Get-From-URL-Screen) for this slot.                   |
| From file       | Navigates to the [Get from File screen](Get-From-File-Screen) for this slot.                 |

### [Save] / [Cancel]

- [Save] assigns the currently focused candidate to this slot. If no candidate is focused (or the focused candidate is the current image), the slot is unchanged.
- [Cancel] discards any candidate additions or removals and returns without changing the slot.

In simple edit mode, both [Save] and [Cancel] return to the [Media Slots screen](Media-Slots-Screen).

In import mode, [Save] navigates to the next step in the import flow:

| Slot            | Next step                                               |
|-----------------|---------------------------------------------------------|
| Loading Screen  | [Title Screen](Media-List-Screen) (import mode)    |
| Title Screen    | [Gameplay Screen](Media-List-Screen) (import mode) |
| Gameplay Screen | [Cover Thumbnail](Media-List-Screen) (import mode) |
| Cover Thumbnail | [Import Controls screen](Import-Controls-Screen)        |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>
