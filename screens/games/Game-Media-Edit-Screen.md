## Primary Purpose

Select an image for a media slot from candidates or a local/remote source.

## Main Screen Design

### Simple edit mode

Used when reached from [Game Management screen](Game-Management-Screen).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – <Slot Name>                                                  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────┐ │ ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │                │ │ │              │  │              │  │               │  │
│  │    Current     │ │ │              │  │              │  │               │  │
│  │                │ │ │              │  │              │  │               │  │
│  └────────────────┘ │ └──────────────┘  └──────────────┘  └───────────────┘  │
│                     │ ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│                     │ │              │  │              │  │               │  │
│                     │ │              │  │              │  │     [Add]     │  │
│                     │ │              │  │              │  │               │  │
│                     │ └──────────────┘  └──────────────┘  └───────────────┘  │
│                                                                              │
│  [Reset]   [Save]                                                            │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Import mode

Used when reached from the import flow.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import – <Slot Name> - <Source>:<Source Id>                                 │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────┐ │ ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │                │ │ │              │  │              │  │               │  │
│  │    Current     │ │ │              │  │              │  │               │  │
│  │                │ │ │              │  │              │  │               │  │
│  └────────────────┘ │ └──────────────┘  └──────────────┘  └───────────────┘  │
│                     │ ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│                     │ │              │  │              │  │               │  │
│                     │ │              │  │              │  │     [Add]     │  │
│                     │ │              │  │              │  │               │  │
│                     │ └──────────────┘  └──────────────┘  └───────────────┘  │
│                                                                              │
│  [Reset]   [Save]                                                            │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the slot being edited and, in import mode, the current step and source<br/>

- Simple edit mode: `<Game Title> – <Slot Name>`
- Import mode: `Import – <Slot Name> - <Source>:<Source Id>`

Where `<Slot Name>` is one of: `Cover Thumbnail`, `Loading Screen`, `Title Screen`, `Gameplay Screen`.

### CURRENT

The leftmost panel shows the image currently assigned to this slot at the same size as the candidate thumbnails, separated from the candidates by a vertical divider. If no image is assigned, the panel is empty.

### CANDIDATES

A 3×2 grid of thumbnail images to the right of the divider. Each thumbnail represents a candidate image — either fetched from the third-party source in import mode, or added via [Add]. Thumbnails are displayed at the aspect ratio for this slot — see [Media](Media).

The last cell of the grid contains the [Add] action rather than an image. If there are fewer than five candidate images, the remaining cells before [Add] are empty.

Focusing a thumbnail highlights it. The focused thumbnail does not automatically become the selected image — [Save] commits the choice.

Regardless of the source image dimensions, Load!64 will resize the selected image to fit the expected dimensions for this slot on save. See [Media](Media) for expected dimensions per slot.

Selecting an `Unknown` (uncategorised) image from the third-party source and saving records the user's assignment of that image to this slot. This data is submitted to the Load!64 online service to improve future automatic categorisation.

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

| Option    | Behaviour                                                                                |
|-----------|------------------------------------------------------------------------------------------|
| From file | Opens the OS file picker. The selected image is added to the candidate grid and focused. |
| From URL  | Opens a URL input overlay. The fetched image is added to the candidate grid and focused. |

URL input overlay:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                   ┌───────────────────────────────────────┐                  │
│                   │ URL: _                                │                  │
│                   └───────────────────────────────────────┘                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### [Reset] / [Save]

- [Reset] restores the slot to the image it held when this screen was first opened.
- [Save] assigns the currently focused candidate to this slot. If no candidate is focused (or the focused candidate is the current image), the slot is unchanged.

In simple edit mode, [Save] returns to the [Game Management screen](Game-Management-Screen).

In import mode, [Save] navigates to the next step in the import flow:

| Slot            | Next step                                        |
|-----------------|--------------------------------------------------|
| Loading Screen  | [Title Screen](Game-Media-Edit-Screen) (import mode)  |
| Title Screen    | [Gameplay Screen](Game-Media-Edit-Screen) (import mode) |
| Gameplay Screen | [Cover Thumbnail](Game-Media-Edit-Screen) (import mode) |
| Cover Thumbnail | [Import Controls screen](Import-Controls-Screen) |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display error messages<br/>

After a file or URL error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Error message>                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```
