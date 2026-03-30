## Primary Purpose

Edit game info fields, and optionally review and apply values imported from a third-party source.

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
│  │  Sort Title                                                            │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ Last Ninja, The (1987)_ │  [Generate]                               │  │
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

Used when reached from the import flow. Only fields where the imported value differs from the current stored value show the imported input and `[<]` button.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import – Game Info - <Source>:<Source Id>                                   │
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
│  │  Sort Title                                                            │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ Last Ninja, The (1987)_ │  [Generate]                               │  │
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
│  │  Sort Title                                                            │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ Last Ninja, The (1987)_ │  [Generate]                               │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Notes                                                                 │  │
│  │  ┌─────────────────────────┐      ┌─────────────────────────┐          │  │
│  │  │ _                       │  [<] │ Classic arcade…         │          │  │
│  │  │                         │      │                         │          │  │
│  │  └─────────────────────────┘      └─────────────────────────┘          │  │
│  │                                                                        │  │
│  │  [Save]   [Reset]                                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the screen and, in import mode, the source being imported from<br/>

- Simple edit mode: `<Game Title> – Game Info`
- Import mode: `Import – Game Info - <Source>:<Source Id>`

### FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Edit game info fields, and in import mode review and apply imported values field by field<br/>

| Field      | Type             | Required | Notes                                                             |
|------------|------------------|----------|-------------------------------------------------------------------|
| Title      | Text input       | Yes      | Must not be empty.                                                |
| Publisher  | Text input       | No       |                                                                   |
| Year       | Text input       | No       |                                                                   |
| Sort Title | Text input       | Yes      | Must not be empty. Editable or generatable via the [Generate] CTA |
| Notes      | Multi-line input | No       |                                                                   |

In import mode, fields where the imported value differs from the current stored value show a read-only imported input to the right and a `[<]` button between them. Fields that already match show only the current input. Sort Title is never supplied by third-party sources and is excluded from this mechanism.

### [Generate] button

Appears alongside the Sort Title input in both modes. Pressing it re-derives Sort Title from the current values of the Title and Year inputs using the same derivation rules applied at import. Any manually entered value is overwritten. Focus moves to the Sort Title input after generating, allowing immediate editing.

### [<] button

Import mode only. Appears between the current and imported inputs for each field where the values differ. Pressing it copies the imported value into the current input. Focus moves to the current input after copying, allowing immediate editing.

Long imported values (e.g. Notes) are truncated in the imported input with a trailing `…`. The full value is copied when `[<]` is pressed.

### [Save] / [Cancel] / [Reset]

In simple edit mode:

- [Save] saves the current field values to the game record and returns to the [Game Management screen](Game-Management-Screen).
- [Cancel] discards changes and returns to the [Game Management screen](Game-Management-Screen).

In import mode:

- [Save] saves the current field values to the game record, records acceptance or rejection of each imported value for confidence tracking, and navigates to the [Game Media Edit screen](Game-Media-Edit-Screen) for the Loading Screen slot.
- [Reset] restores all inputs to the values they held when this screen was first opened. Does not affect the imported values.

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

### Confidence Tracking

Import mode only. When [Save] is pressed, Load!64 records the outcome for each field against the third-party source:

- Field value matches imported value → acceptance recorded
- Field value differs from imported value (user typed their own or pressed [Reset]) → rejection recorded

This data is submitted to the Load!64 online service to improve confidence scores for the source. See [Game Import](Game-Import) for details.

### Validation Rules

| Name  | Type   | Required | Notes              |
|-------|--------|----------|--------------------|
| Title | String | Yes      | Must not be empty. |
