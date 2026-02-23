## 1. Location

**Purpose**: Defines how a specific OS level Device maps raw input events to Load!64's canonical controls.<br/>
**Location**: `<data-dir>/controllers/<device-name-slug>--<guid>.toml`<br/>
**Required**: No<br/>

When a new controller is detected, Load!64:

1. Attempts to determine the controller family from the device name
2. Allows the user to confirm the detected controller family, select a different family, create a new family, or skip family configuration
3. Gathers control mappings (optional, overrides family parameters)
4. Gathers VICE command line arguments (optional, overrides family parameters)
5. Gathers environment variables (optional, overrides family parameters)
6. Saves the controller configuration file

## 2. Parameters

| Name               | Type         | Required | Notes |
|--------------------|--------------|----------|-------|
| id                 | string       | yes      | Full Device GUID |
| name               | string       | yes      | Device display name |
| family             | string       | no       | Controller family slug |
| controls           | table        | no       | Control mappings (overrides controller family parameters) |
| vice_args          | string array | no       | VICE command line arguments (overrides controller family parameters) |
| env_vars           | string array | no       | Environment variables (overrides controller family parameters) |

## 3. Controls Parameters

| Name           | Type   | Required | Notes |
|----------------|--------|----------|-------|
| control_name   | string | yes      | Label printed on the physical controller button (used as merge key) |
| canonical_name | string | no       | Load!64 canonical control name (e.g., button_south). Optional in controller config; inherits from family if omitted. |
| event          | string | no       | OS event identifier (e.g., button_0, axis_1). Optional in controller config; inherits from family if omitted. |
| display_order  | number | no       | Determines control ordering in UI and configuration prompts. Optional in controller config; inherits from family if omitted. |

## 4. Example

``` toml
id = "030000005e040000..."
name = "Logitech Dual Action"
family = "logitech"

# Swap the A and B button events
[[controls]]
control_name = "A"
event = "button_1"

[[controls]]
control_name = "B"
event = "button_0"

# Lower the threshold
vice_args = [
  "-joythreshold 10000",
]

# Enable SDL MFI
env_vars = [
  "SDL_JOYSTICK_MFI=1"
]
```

## 5. Override Merge Behaviour

Controls are merged by control_name with controller family's controls.

**Merge rules**:
- Match key: `control_name`
- Specified fields in controller config override family values
- Unspecified fields inherit from family
- Controls defined only in the family remain unchanged
- Controls defined only in the controller config are added

In the example above, the controller configuration overrides only the `event` field for controls "A" and "B", while inheriting their `canonical_name` and `display_order` from the logitech family.

## 6. Validation

When the audit process builds the controller configuration cache, it validates the merged configuration:

**Validation Errors (Fail)**:
- All controls must have all required fields after merging (control_name, canonical_name, event, display_order)
- All display_order values must be unique within the merged control set
- All control_name values must be unique within the merged control set

**Validation Warnings (Continue)**:
- Duplicate event identifiers across different controls (may indicate configuration error, though multiple buttons can legitimately fire the same event)

This approach allows controller configurations to use partial override syntax while ensuring the final merged configuration is complete and valid before runtime.
