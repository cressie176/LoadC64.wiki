## Primary Purpose

Add or edit a ROM file entry for a game.

## Main Screen Design

When adding a new ROM:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – ROMs                                                         │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌───────────────────────────────────────┐            │  │
│  │   File            │ -                                     │  [Browse]  │  │
│  │                   └───────────────────────────────────────┘            │  │
│  │                                                                        │  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │   Label           │ _                                               │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │   [Save]   [Cancel]                                                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When editing an existing ROM:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – ROMs                                                         │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌───────────────────────────────────────┐            │  │
│  │   File            │ last-ninja-disk1.d64                  │  [Browse]  │  │
│  │                   └───────────────────────────────────────┘            │  │
│  │                                                                        │  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │   Label           │ Disk 1_                                         │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │   [Save]   [Cancel]                                                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the game these ROMs belong to<br/>

### FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Select a ROM file and set its label<br/>

Fields are pre-populated when editing an existing ROM, or empty when adding a new one.

#### File

The path to the ROM file. Can be typed directly or selected via the OS file picker opened by [Browse]. When a file is selected, the Label field is automatically populated with a default derived from the filename (see Label below).

When editing an existing ROM, selecting a new file via [Browse] replaces the current file. Load!64 copies the selected file into the game directory.

#### Label

The display name shown when selecting or swapping disks (e.g. `Disk 1`, `Side A`, `Save Disk`).

When a file is selected, Load!64 attempts to derive a default label using the following priority:

1. **Filename pattern** — if the filename contains a number (e.g. `disk1.d64`, `Disk_2.d64`, `game-tape2.tap`), the label is derived as `Disk <n>`, `Tape <n>`, or `Cartridge <n>` based on the file extension.
2. **Single ROM** — if this is the only ROM of its type, the label defaults to `Disk 1`, `Tape 1`, or `Cartridge 1`.
3. **Filename fallback** — the filename without extension is used as the label.

The user can always edit the derived label before saving.

### [Save] / [Cancel]

- [Save] saves the ROM entry and returns to the [Game ROM List screen](Game-ROM-List-Screen).
- [Cancel] discards changes and returns to the [Game ROM List screen](Game-ROM-List-Screen).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display validation errors<br/>

After a validation error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Error message>                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Validation Rules

| Name  | Type   | Required | Notes                                                        |
|-------|--------|----------|--------------------------------------------------------------|
| File  | String | Yes      | Must not be empty. Must be an existing, supported ROM file.  |
| Label | String | Yes      | Must not be empty.                                           |
