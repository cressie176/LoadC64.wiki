## Primary Purpose

Assign images to the Loading, Title, and Gameplay screenshot slots by selecting from candidates or adding new ones.

## Main Screen Design

### Standard mode

Reached from the [Game Management screen](Game-Management-Screen). The left panel shows the currently assigned image for each slot. The highlighted slot is the current assignment target.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Screenshots                                          [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────────┐ │ ┌──────────────┐  ┌──────────────┐  ┌─────────────┐  │
│  │ ░░░░░░░░░░░░░░░░ │ │ │              │  │              │  │             │  │
│  │ ░░░░ current ░░░ │ │ │              │  │              │  │             │  │
│  │ ░░░░░░░░░░░░░░░░ │ │ └──────────────┘  └──────────────┘  └─────────────┘  │
│  └──────────────────┘ │ ┌──────────────┐  ┌──────────────┐  ┌─────────────┐  │
│  Loading              │ │              │  │              │  │             │  │
│  ┌──────────────────┐ │ │              │  │              │  │   [Add]     │  │
│  │                  │ │ │              │  │              │  │             │  │
│  │                  │ │ └──────────────┘  └──────────────┘  └─────────────┘  │
│  │                  │ │                                                      │
│  └──────────────────┘ │                                                      │
│  Title                │                                                      │
│  ┌──────────────────┐ │                                                      │
│  │                  │ │                                                      │
│  │                  │ │                                                      │
│  │                  │ │                                                      │
│  └──────────────────┘ │                                                      │
│  Gameplay             │                                                      │
│                                                                              │
│  [Fetch]   [Save]   [Cancel]                                                 │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

`░` cells indicate the currently selected (highlighted) slot.

### Import mode

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Screenshots                                [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────────┐ │ ┌──────────────┐  ┌──────────────┐  ┌─────────────┐  │
│  │ ░░░░░░░░░░░░░░░░ │ │ │              │  │              │  │             │  │
│  │ ░░░░ current ░░░ │ │ │              │  │              │  │             │  │
│  │ ░░░░░░░░░░░░░░░░ │ │ └──────────────┘  └──────────────┘  └─────────────┘  │
│  └──────────────────┘ │ ┌──────────────┐  ┌──────────────┐  ┌─────────────┐  │
│  Loading              │ │              │  │              │  │             │  │
│  ┌──────────────────┐ │ │              │  │              │  │   [Add]     │  │
│  │                  │ │ │              │  │              │  │             │  │
│  │                  │ │ └──────────────┘  └──────────────┘  └─────────────┘  │
│  │                  │ │                                                      │
│  └──────────────────┘ │                                                      │
│  Title                │                                                      │
│  ┌──────────────────┐ │                                                      │
│  │                  │ │                                                      │
│  │                  │ │                                                      │
│  │                  │ │                                                      │
│  └──────────────────┘ │                                                      │
│  Gameplay             │                                                      │
│                                                                              │
│  [Fetch]   [Save]   [Cancel]                                                 │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the game and provide a back action<br/>

- In standard mode the title is `<Game Title> > Screenshots`.
- In import mode the title is `Import Games > <Title> > Screenshots`.
- See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

### [Back] CTA

In standard mode, returns to the [Game Management screen](Game-Management-Screen).

In import mode, returns to the [Cover Art screen](Cover-Art-Screen).

## Left Panel — Slots

**Focusable:** Yes (one of two focus regions; see Navigation below)<br/>
**Interactive:** Yes<br/>
**Purpose:** Show the currently assigned images and indicate which slot is the current assignment target<br/>

A vertical panel on the left side of the screen, separated from the candidates by a vertical divider. Three slots are stacked top to bottom:

| Slot     | Label    |
|----------|----------|
| Loading  | Loading  |
| Title    | Title    |
| Gameplay | Gameplay |

Each slot shows the image currently saved for that slot at the same size as the candidate thumbnails. The label appears beneath each slot. If no image is assigned, the slot area is empty.

One slot is always highlighted as the **current slot** — the assignment target. Assigning a candidate applies it to the current slot. On first entry, the Loading slot is highlighted.

The left panel shows a preview of the current assignment for each slot. When the user assigns a candidate to the current slot (by pressing Enter in the Candidates panel), that slot's image updates immediately to show the assigned candidate. On [Save] all assignments become permanent; on [Cancel] all slot images revert to their previously saved state.

## Right Panel — Candidates

**Focusable:** Yes (one of two focus regions; see Navigation below)<br/>
**Interactive:** Yes<br/>
**Purpose:** Show candidate images available for assignment to the current slot<br/>

A 3-column grid of thumbnail images to the right of the divider. Candidates are shared across all three slots — the same grid is used regardless of which slot is current.

Candidates fill the grid left-to-right, top-to-bottom. Only cells with an actual candidate image are shown — there are no empty placeholder cells. The [Add] cell appears immediately after the last candidate and always remains last.

The grid holds a maximum of 8 candidate images. Once 8 candidates are present, [Add] is shown but disabled.

Thumbnails are displayed at the screenshot aspect ratio (1280 × 800). See [Media](Media) for expected dimensions.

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

Selecting a catalogue fetches screenshots from that catalogue and adds the results to the candidates grid. A single fetch may return multiple candidates. The fetch uses the Pattern B async operation (see [User Experience](User-Experience)). While fetching, the bottom bar shows a progress message.

Because some catalogues do not distinguish between loading, title, and gameplay screenshots, all fetched images land in the shared candidates grid. The user visually identifies each image and assigns it to the appropriate slot.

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

- [Save] commits all current slot assignments. Any slot that had a candidate assigned to it during this session is updated; slots that were not touched are unchanged. Returns to the previous screen.
- [Cancel] discards all assignments and candidate additions made during this session. Returns to the previous screen without changing any slot.

In import mode, [Save] navigates to the [Import Controls screen](Import-Controls-Screen).

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display fetch progress, errors, and hints<br/>

## Navigation

The screen has three focus regions: the **Slots** panel (left), the **Candidates** panel (right), and the **Actions** row ([Fetch] / [Save] / [Cancel]). Tab cycles between them and the [Back] CTA in the top bar.

**Tab order:** Slots → Candidates → Actions → [Back] → Slots

### Slots panel

| Input     | Behaviour                                  |
|-----------|--------------------------------------------|
| Up / Down | Move highlight to the previous / next slot |
| Tab       | Move focus to the Candidates panel         |

### Candidates panel

| Input                    | Behaviour                                        |
|--------------------------|--------------------------------------------------|
| Up / Down / Left / Right | Move focus between candidate thumbnails          |
| Enter                    | Assign the focused candidate to the current slot |
| Tab                      | Move focus to the Actions row                    |

### Actions row

| Input        | Behaviour                                    |
|--------------|----------------------------------------------|
| Left / Right | Move focus between [Fetch], [Save], [Cancel] |
| Enter        | Activate the focused action                  |
| Tab          | Move focus to the [Back] CTA in the top bar  |

Assigning a candidate to a slot does not automatically advance the current slot highlight. The user must move to the next slot manually via the Slots panel.
