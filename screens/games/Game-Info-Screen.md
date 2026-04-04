## Primary Purpose

Edit game info fields, and optionally review and apply values imported from a third party catalogue.

## Main Screen Design

### Simple edit mode

Used when reached from [Game Management screen](Game-Management-Screen).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Game Info                                                    │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  Title                                                                 │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ The Last Ninja_         │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Publisher                                                             │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ System 3_               │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Year                                                                  │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ 1987_                   │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Colour Encoding                                                       │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ PAL                  \/ │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  True Drive Emulation                                                  │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ No                   \/ │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Notes                                                                 │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ _                       │                                           │  │
│  │  │                         │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  [Save]   [Cancel]                                                     │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Import mode

Used when reached from the import flow. Only fields where the imported value differs from the current value show the imported input and `[<]` button. Colour Encoding and True Drive Emulation are always shown but are not supplied by third party catalogues — they are editable dropdowns in both modes.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import – Game Info - <Source>                                               │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  Title                                                                 │  │
│  │  ┌─────────────────────────┐       ┌─────────────────────────┐         │  │
│  │  │ The Last Ninja_         │  [<]  │ Last Ninja, The         │         │  │
│  │  └─────────────────────────┘       └─────────────────────────┘         │  │
│  │                                                                        │  │
│  │  Publisher                                                             │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ System 3_               │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Year                                                                  │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ 1987_                   │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Colour Encoding                                                       │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ PAL                  \/ │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  True Drive Emulation                                                  │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ No                   \/ │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Notes                                                                 │  │
│  │  ┌─────────────────────────┐       ┌─────────────────────────┐         │  │
│  │  │ _                       │  [<]  │ Classic arcade…         │         │  │
│  │  │                         │       │                         │         │  │
│  │  └─────────────────────────┘       └─────────────────────────┘         │  │
│  │                                                                        │  │
│  │  [Save]   [Reset]                                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the screen and the current mode<br/>

- Simple edit mode: `<Game Title> – Game Info`
- Import mode: `Import – <Source>`

## FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Edit game info fields, and in import mode review and apply imported values field by field<br/>

| Field                 | Type             | Required | Notes                                                |
|-----------------------|------------------|----------|------------------------------------------------------|
| Title                 | Text input       | Yes      | Must not be empty.                                   |
| Publisher             | Text input       | No       |                                                      |
| Year                  | Text input       | No       |                                                      |
| Colour Encoding       | Dropdown         | Yes      | PAL, NTSC, or Unknown. Defaults to Unknown.          |
| True Drive Emulation  | Dropdown         | Yes      | Yes or No. Defaults to No.                           |
| Notes                 | Multi-line input | No       |                                                      |

In import mode, fields where the imported value differs from the current value show a read-only imported input to the right and a `[<]` button between them. Fields that already match show only the current input. Colour Encoding and True Drive Emulation are not supplied by third party catalogues and are never shown in the two-column import layout.

### Colour Encoding values

| Option  | Stored value |
|---------|--------------|
| PAL     | `pal`        |
| NTSC    | `ntsc`       |
| Unknown | `unknown`    |

### True Drive Emulation values

| Option | Stored value |
|--------|--------------|
| Yes    | `true`       |
| No     | `false`      |

### [<] button

Import mode only. Appears between the current and imported inputs for each field where the values differ. Pressing it copies the imported value into the current input. Focus moves to the current input after copying, allowing immediate editing.

Long imported values (e.g. Notes) are truncated in the imported input with a trailing `…`. The full value is copied when `[<]` is pressed.

### [Save] / [Cancel] / [Reset]

In simple edit mode:

- [Save] saves the current field values to the game record and returns to the [Game Management screen](Game-Management-Screen).
- [Cancel] discards changes and returns to the [Game Management screen](Game-Management-Screen).

In import mode:

- [Save] saves the current field values to the game record, records acceptance or rejection of each imported value for confidence tracking, and navigates to the [Import Media screen](Import-Media-Screen).
- [Reset] restores all inputs to the values they held when this screen was first entered in this import session. Does not affect the imported values.

## BOTTOM BAR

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

## Behaviour

- In import mode, Escape returns to the [Game Catalogue Sources List screen](Game-Catalogue-Sources-List-Screen) without saving.

## Confidence Tracking

Import mode only. When [Save] is pressed, Load!64 records the outcome for each field against the third party catalogue:

- Field value matches imported value → acceptance recorded
- Field value differs from imported value (user typed their own or pressed [Reset]) → rejection recorded

This data is submitted to the Load!64 Catalogue to improve confidence scores for the catalogue. See [Game Import](Game-Import) for details.

## Validation Rules

| Name  | Type   | Required | Notes              |
|-------|--------|----------|--------------------|
| Title | String | Yes      | Must not be empty. |
