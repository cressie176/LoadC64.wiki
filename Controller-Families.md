## 1. Overview
```
controller-families/
└── <controller-family-slug>.toml
```

**Required**: No<br/>
**Auto-generated**: Yes (when user creates a new controller family)<br/>

Defines a reusable configuration template for a brand or series of controllers that share common characteristics.

**Important**: Controller family mappings serve as a **seed template** for devices in that family. Event identifiers are **per-device** and may vary even within a family due to driver variations, firmware versions, or mode switches (e.g., XInput vs DirectInput). Controller configurations are the **source of truth** for event identifiers. Families primarily capture:

- Human friendly control names (e.g. "A", "B", "X", "Y", "Left Shoulder", "Left Trigger", etc.)
- Canonical control name
- Optional environment variables

When a device's actual event identifiers differ from the family template, create a controller configuration that overrides the specific events.

## 2. Parameters

| Name           | Type         | Required | Notes |
|----------------|--------------|----------|-------|
| name           | string       | yes      | Display name for this controller family |
| controls       | table        | no       | Control mappings |
| env_vars       | string array | no       | Environment variables in `KEY=VALUE` format |

## 3. Controls Parameters

| Name           | Type   | Required | Notes |
|----------------|--------|----------|-------|
| control_name   | string | yes      | Label printed on the physical controller button |
| canonical_name | string | yes      | Load!64 canonical control name (e.g., button_south) |
| event          | string | yes      | OS event identifier (e.g., button_0, axis_1). May vary between devices in the same family due to driver or firmware differences. |

## 4. Example

```toml
name = "Logitech"

[[controls]]
control_name = "A"
canonical_name = "button_south"
event = "button_0"

[[controls]]
control_name = "B"
canonical_name = "button_east"
event = "button_1"

[[controls]]
control_name = "X"
canonical_name = "button_west"
event = "button_2"

[[controls]]
control_name = "Y"
canonical_name = "button_north"
event = "button_3"

[[controls]]
control_name = "Start"
canonical_name = "start"
event = "button_7"

[[controls]]
control_name = "Back"
canonical_name = "back"
event = "button_8"

env_vars = [
  "SDL_JOYSTICK_MFI=0"
]
```

