## 1. Overview

```
┌────────────────────────────────────┐                 ┌───────────────────────────────┐
│                                    │╲               ╱│                               │
│              Machine               │──┼────────────○─│             Game              │
│                                    │╱               ╲│                               │
├────────────────────────────────────┤                 └───────────────────────────────┘
│ id: integer [pk]                   │
│ name: platforms [unique, required] │
│ binary: text                       │
└────────────────────────────────────┘
```

A machine represents a specific Commodore platform (e.g. C64, C128) and the VICE binary used to emulate it. Games are associated with a machine to determine which emulator binary is launched. The `name` field is constrained to the `platforms` enumeration of supported platform identifiers.

## 2. Tables

### Machine

| Field  | Type      | PK  | FK  | Nullable | Unique | Description                                                          |
|--------|-----------|-----|-----|----------|--------|----------------------------------------------------------------------|
| id     | integer   | yes |     |          |        | Surrogate primary key.                                               |
| name   | platforms |     |     |          | yes    | Platform identifier (e.g. `"c64"`, `"c128"`).                        |
| binary | text      |     |     | yes      |        | Path to the VICE binary for this platform (e.g. `"/usr/bin/x64sc"`). |

## 3. Example

**machine**

| id | name | binary          |
|----|------|-----------------|
| 1  | c64  | /usr/bin/x64sc  |
| 2  | c128 | /usr/bin/x128   |
