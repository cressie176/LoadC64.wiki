## 1. Location

```
controller-families/
├── nintendo.toml
├── logitech.toml
├── playstation.toml
└── xbox.toml
```

**Purpose**: Defines a reusable configuration template for a brand or series of controllers that share common characteristics.<br/>
**Location**: `<data-dir>/controller-families/<controller-family-slug>.toml`<br/>
**Required**: No<br/>

When creating a new controller family, Load!64 gathers the following information before saving the file:

1. Controller family name
2. Control mappings (control name, canonical name, event identifier, display order)
3. VICE command line arguments (optional)
4. Environment variables (optional)

**Important**: Controller family mappings serve as a **seed template** for devices in that family. Event identifiers are **per-device** and may vary even within a family due to driver variations, firmware versions, or mode switches (e.g., XInput vs DirectInput). Controller configurations are the **source of truth** for event identifiers. Families primarily capture:

- Human friendly control names (e.g. "A", "B", "X", "Y", "Left Shoulder", "Left Trigger", etc.)
- Canonical control name
- Display ordering
- Optional VICE arguments and environment variables

When a device's actual event identifiers differ from the family template, create a controller configuration that overrides the specific events.

## 2. Parameters

| Name           | Type         | Required | Notes |
|----------------|--------------|----------|-------|
| name           | string       | yes      | Display name for this controller family |
| controls       | table        | no       | Control mappings |
| vice_args      | string array | no       | VICE command line arguments |
| env_vars       | string array | no       | Environment variables in `KEY=VALUE` format |

## 3. Controls Parameters

| Name           | Type   | Required | Notes |
|----------------|--------|----------|-------|
| control_name   | string | yes      | Label printed on the physical controller button |
| canonical_name | string | yes      | Load!64 canonical control name (e.g., button_south) |
| event          | string | yes      | OS event identifier (e.g., button_0, axis_1). May vary between devices in the same family due to driver or firmware differences. |
| display_order  | number | yes      | Determines control ordering in UI and configuration prompts |

## 4. Example

```toml
name = "Logitech"

[[controls]]
control_name = "A"
canonical_name = "button_south"
event = "button_0"
display_order = 10

[[controls]]
control_name = "B"
canonical_name = "button_east"
event = "button_1"
display_order = 20

[[controls]]
control_name = "X"
canonical_name = "button_west"
event = "button_2"
display_order = 30

[[controls]]
control_name = "Y"
canonical_name = "button_north"
event = "button_3"
display_order = 40

[[controls]]
control_name = "Start"
canonical_name = "start"
event = "button_7"
display_order = 50

[[controls]]
control_name = "Back"
canonical_name = "back"
event = "button_8"
display_order = 60

vice_args = [
  "-joythreshold 15000",
  "-joyfuzz 5000",
]

env_vars = [
  "SDL_JOYSTICK_MFI=0"
]
```

**Notes on display_order**:
- The `display_order` must be unique within a controller family configuration.
- Individual controller configurations can override control mappings from their family, including the `display_order`.
- When overriding controls in a controller configuration, the `display_order` values only need to be unique within that controller's complete set of controls (combining family template and controller overrides).
