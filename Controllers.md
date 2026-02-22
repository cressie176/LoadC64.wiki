# 1. Controllers Are Complicated

Controllers appear simple. In reality they span the boundaries between hardware, operating systems, input APIs and the VICE emulator. A single Controller can:

  - Be reported under different names on different operating systems.
  - Present different button semantics depending on a hardware switch.
  - Be assigned different Device indices by the operating system or emulator depending on connection order.
  - Be interpreted differently by different APIs.
  - Have printed button labels that do not match other vendors.

For example, the Logitech F310 is often detected as "Logitech Dual Action". It includes an X/D hardware switch. In X mode it behaves like an Xbox-style controller. In D mode it behaves like a DirectInput device with different semantics. The Controller hardware is identical. The Device representation is not.

Load!64 separates these concerns so that controller behaviour is deterministic and reproducible when launching VICE.

# 2. Layered Model

| Layer | Name                          | Description |
|-------|------------------------------|------------|
| 4     | Emulator Integration         | Converts Load!64’s canonical controls into emulator specific configuration such as VJM files and emulator Device indices. |
| 3     | Load!64                      | Defines the stable, emulator-independent representation of a Device, mapping raw event identifiers to canonical controls. |
| 2     | OS / Driver                  | The OS abstraction of a Controller, exposing a GUID, a session scoped Device index and a stream of input events. |
| 1     | Controller Hardware          | The real controller held by the user, with physical buttons, sticks and triggers generating electrical signals. |

The layered model separates concerns that are often conflated in controller handling: physical hardware, operating system abstractions, application-level modelling and emulator configuration. Each layer has a clearly defined responsibility and a well-understood source of truth for its data.

Without these boundaries, concepts bleed into one another. Device indices get treated as stable identifiers. Physical button labels are confused with logical intent. Emulator specific configuration leaks into core application logic. The result is fragile mappings that change when controllers are reconnected, appear on the wrong C64 port, or require constant manual reconfiguration.

By defining explicit layers, Load!64 can anchor identity at the correct level (the Device GUID in the OS layer), normalise intent at the application layer using canonical logical controls, and isolate emulator specific behaviour at the integration layer. This makes joystick mappings predictable, portable and maintainable, rather than incidental side effects of connection order and platform quirks.

## 2.1 Example Configuration Flow

The following diagram illustrates how physical button presses map through all four layers. Two streams converge at VJM generation: 

1. The Controller Button to Canonical Control Mapping
2. The Game Control to Canonical Control Mapping

```
Controller Button => Canonical Control                     Game Control => Canonical Control
┌───────────────────────────────────────────────────┐      ┌─────────────────────────────────────────────┐
│ Layer 1: Controller Hardware                      │      │ Layer 3: Game Model                         │
│                                                   │      │                                             │
│ Physical button "A"                               │      │ # games/atic-atac--28373/game.toml          │
│ Physical button "X"                               │      │                                             │
└─────────────────────────┬─────────────────────────┘      │ [[ports]]                                   │
                          │                                │ id = 2                                      │
                          ▼                                │ player = 1                                  │
┌───────────────────────────────────────────────────┐      │                                             │
│ Layer 2: OS / Driver                              │      │ [[controls]]                                │
│                                                   │      │ id = "fire"                                 │
│ Device GUID: 030000005e040000...                  │      │ label = "Fire"                              │
│ Device Index: 0                                   │      │                                             │
│ Device Name: Logitech Dual Action                 │      │ [[controls]]                                │
│ Event: button_<n>                                 │      │ id = "space"                                │
└─────────────────────────┬─────────────────────────┘      │ alias = "pick_up"                           │
                          │                                │ label = "Pick Up / Drop"                    │
                          ▼                                └──────────────────────┬──────────────────────┘
┌───────────────────────────────────────────────────┐                             │
│ Layer 3: Session                                  │                             │
│                                                   │                             │
│ Player 1 Controller: 030000005e040000...          │                             │
└─────────────────────────┬─────────────────────────┘                             │
                          │                                                       │
                          ▼                                                       ▼
┌───────────────────────────────────────────────────┐      ┌─────────────────────────────────────────────┐
│ Layer 3: Controller Model                         │      │ Layer 3: Launch Configuration               │
│                                                   │      │                                             │
│ # controller-families/logitech.toml               │      │ # games/atic-atac--28373/launch.toml        │
│ # controllers/logitech-dual-action--<guid>.toml   │      │                                             │
│                                                   │      │                                             │
│ [[controls]]                                      │      │ [[controls]]                                │
│ control_name = "A"                                │      │ button_south = "fire"                       │
│ canonical_name = "button_south"                   │      │ button_west = "pick_up"                     │
│ event = "button_0"                                │      └──────────────────────┬──────────────────────┘
│                                                   │                             │
│ [[controls]]                                      │                             │
│ control_name = "X"                                │                             │
│ canonical_name = "button_west"                    │                             │
│ event = "button_1"                                │                             │
└─────────────────────────┬─────────────────────────┘                             │
                          │                                                       │
                          │                                                       │
                          └───────────────────────────┬───────────────────────────┘
                                                      │
                                                      ▼
                          ┌───────────────────────────────────────────────────────┐
                          │ Layer 4: VJM Generation                               │
                          │                                                       │
                          │ 0 1 0 1 16                                            │
                          │ │ │ │ │ └───── pin 16 (fire)                          │
                          │ │ │ │ └─────── action 1 (joystick)                    │
                          │ │ │ └───────── button index 0 (OS button_0)           │
                          │ │ └─────────── input type 1 (button)                  │
                          │ └───────────── VICE Device Index 0                    │
                          │                                                       │
                          │ 0 1 1 2 7 4                                           │
                          │ │ │ │ └─┴─── row 7, col 4 (space)                     │
                          │ │ │ │ └─────── action 2 (keyboard)                    │
                          │ │ │ └───────── button index 1 (OS button_1)           │
                          │ │ └─────────── input type 1 (button)                  │
                          │ └───────────── VICE Device Index 0                    │
                          └───────────────────────────┬───────────────────────────┘
                                                      │
                                                      ▼
    ┌─────────────────────────────────────────────────────────────────────────────────────────────────────┐
    │ Layer 4: VICE CLI*                                                                                  │
    │                                                                                                     │
    │ x64sc -joydev1 0 -joydev2 4 -joymap generated.vjm <data-dir>/games/atic-attack-28373/roms/disk1.d64 │
    └─────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

\* There is no simple, reliable way to map OS Device Index to VICE Device Index. If two controllers are connected, it is not possible to know which VICE will see as the first or second device. Load!64 will make an educated guess and provides a swap button to correct port assignments if needed. For single-player games, connect only one controller to avoid this issue.

## 2.2 Port Assignment

| Devices | Player 1 | Player 2 | Session | -joydev1           | -joydev2           |
|---------|----------|----------|---------|--------------------|--------------------|
| 1       | Port 2   |          |         | 0 (None)           | 4 (HID joystick 0) |
| 1       | Port 2   |          | Swapped | 4 (HID joystick 0) | 0 (None)           |
| 1       | Port 1   |          |         | 4 (HID joystick 0) | 0 (None)           |
| 1       | Port 1   |          | Swapped | 0 (None)           | 4 (HID joystick 0) |
| 2       | Port 2   | Port 1   |         | 5 (HID joystick 1) | 4 (HID joystick 0) |
| 2       | Port 2   | Port 1   | Swapped | 4 (HID joystick 0) | 5 (HID joystick 1) |
| 2       | Port 1   | Port 2   |         | 4 (HID joystick 0) | 5 (HID joystick 1) |
| 2       | Port 1   | Port 2   | Swapped | 5 (HID joystick 1) | 4 (HID joystick 0) |

## 2.3 Controller Hardware Layer

A Controller is real hardware containing:

  - Face buttons
  - D-pad
  - Shoulder buttons
  - Trigger buttons
  - Thumbsticks
  - Start / Select buttons
  - Optional hardware mode switches

No GUIDs, Device indices or Event identifiers exist here.

## 2.4 OS / Driver Layer

Introduces:

  - Device
  - Device GUID
  - Device Index
  - Events
  - Event Identifiers

Identifiers are stable only within a Session.

### 2.4.1 Events
- button_&lt;n&gt;
- axis_&lt;n&gt;
- hat_&lt;n&gt;_up
- hat_&lt;n&gt;_down
- hat_&lt;n&gt;_left
- hat_&lt;n&gt;_right

### 2.4.2 The D-Pad
Operating systems expose the directional pad in different ways depending on the controller and driver. Some expose it as a hat control with four directional values (hat_0_up, hat_0_down, hat_0_left, hat_0_right), while others expose it as four independent digital buttons (button_&lt;n&gt;). Both representations produce discrete pressed and released states rather than continuous analog values, reflecting the D-pad's digital nature.

Load!64 treats the D-pad conceptually as four discrete directional inputs, mapping whichever OS event identifiers are present (hat or button based) onto the canonical controls: dpad_up, dpad_down, dpad_left and dpad_right. This abstraction allows consistent handling regardless of how the underlying operating system chooses to expose the hardware.

### 2.4.3 Thumbsticks
Unlike buttons that emit discrete on or off signals, an analog thumbstick comprises two independent axes: one for horizontal movement (X) and one for vertical movement (Y). Each axis reports continuous positional data rather than a binary state. Each axis produces a signed value centered around zero. Zero represents the neutral resting position, while the positive and negative extremes represent full deflection in opposite directions. For example, the X axis might report -1.0 for full left, 0.0 for center, and +1.0 for full right.

Load!64 models these inputs as separate axis_&lt;n&gt; events, each carrying both an identifier and a positive or negative magnitude. This preserves the analog nature of thumbstick input, allowing games or emulator configurations to interpret the degree of deflection rather than treating them as simple directional button presses.

## 2.5 Load!64 Layer

Load!64 defines canonical controls:

-   button_south
-   button_east
-   button_west
-   button_north
-   dpad_up
-   dpad_down
-   dpad_left
-   dpad_right
-   left_shoulder
-   right_shoulder
-   left_trigger
-   right_trigger
-   left_stick_x
-   left_stick_y
-   left_stick_press
-   right_stick_x
-   right_stick_y
-   right_stick_press
-   start
-   back

Additional buttons beyond this canonical set are not currently supported.

### 2.5.1 Controller Family
**Purpose**: Defines a reusable template for a brand or series of controllers that share common characteristics. Provides default control mappings, VICE arguments, and environment variables that can be referenced by multiple controller configurations.<br/>
**Location**: `<data-dir>/controller-families/<slug>.toml`<br/>
**Required**: No<br/>

```
controller-families/ 
├── nintendo.toml
├── logitech.toml 
├── playstation.toml 
└── xbox.toml 
```

When creating a new controller family, Load!64 gathers the following information:

1. Controller family name
2. Control mappings (control name, canonical name, event identifier, display order)
3. VICE command line arguments (optional)
4. Environment variables (optional)

The controller family configuration is then saved to `<data-dir>/controller-families/<slug>.toml`.

#### Parameters
| Name           | Type         | Required | Notes |
|----------------|--------------|----------|-------|
| name           | string       | yes      | Display name for this controller family |
| vice_args      | string array | no       | VICE command line arguments |
| env_vars       | string array | no       | Environment variables in `KEY=VALUE` format |

#### Controls Parameters
| Name           | Type   | Required | Notes |
|----------------|--------|----------|-------|
| control_name   | string | yes      | Label printed on the physical controller button |
| canonical_name | string | yes      | Load!64 canonical control name (e.g., button_south) |
| event          | string | yes      | OS event identifier (e.g., button_0, axis_1) |
| display_order  | number | yes      | Determines control ordering in UI and configuration prompts |

#### Example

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
- When overriding controls in a controller configuration, the `display_order` values only need to be unique within that controller's complete set of controls (combining family defaults and controller overrides).

### 2.5.2 Controller Configuration

**Purpose**: Defines how a specific OS level Device maps raw input events to Load!64’s canonical controls.<br/>
**Location**: `<data-dir>/controllers/<slug>--<guid>.toml`<br/>
**Required**: No<br/>

When a new controller is detected, Load!64:

1. Attempts to determine the controller family from the device name
2. Allows the user to confirm the detected family, select a different existing family, create a new controller family, or skip configuration
3. Gathers control mappings (optional, defaults to family controls)
4. Gathers VICE command line arguments (optional, overrides family arguments)
5. Gathers environment variables (optional, overrides family variables)
6. Saves the controller configuration file in `<data-dir>/controllers/<slug>--<guid>.toml`

#### Parameters

| Name               | Type         | Required | Notes |
|--------------------|--------------|----------|-------|
| id                 | string       | yes      | Full Device GUID |
| name               | string       | yes      | Device display name |
| family             | string       | no       | Controller family slug |
| vice_args          | string array | no       | VICE command line arguments (overrides controller family parameters) |
| env_vars           | string array | no       | Environment variables (overrides controller family parameters) |
| controls           | table        | no       | Control mappings (overrides controller family parameters) |

#### Controls Parameters
| Name           | Type   | Required | Notes |
|----------------|--------|----------|-------|
| control_name   | string | yes      | Label printed on the physical controller button |
| canonical_name | string | yes      | Load!64 canonical control name (e.g., button_south) |
| event          | string | yes      | OS event identifier (e.g., button_0, axis_1) |
| display_order  | number | yes      | Determines control ordering in UI and configuration prompts |

#### Example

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

### 2.5.3 Game Configuration

Game configuration defines which C64 ports are used by a game and which controls are available for each port. Games specify controls using canonical control names (e.g., fire, space) that can be mapped to physical controller inputs via the launch configuration. The detailed structure and parameters are documented separately.

### 2.5.4 Launch Configuration

Launch configuration maps game-specific controls to canonical controls for each player. This allows the same controller to behave differently depending on the game's control scheme. For example, button_south might map to "fire" in one game and "jump" in another. The detailed structure and parameters are documented separately.


## 2.6 Emulator Integration Layer

The Emulator Integration Layer translates Load!64's canonical representation into VICE-specific configuration. At startup, VICE enumerates connected Devices and assigns each a VICE Device Index. Load!64 generates VJM files that map OS-level events to C64 joystick or keyboard inputs, then passes these to VICE along with command line arguments that specify which VICE Device Index should control which C64 Port (Port 1 or Port 2). This layer isolates emulator specific details from the rest of the application.

### 2.6.1 VICE Command Line Arguments

VICE command line arguments can be specified at multiple levels (controller family, controller configuration, profiles, and launch configuration). When launching VICE, Load!64 combines arguments from all applicable sources along with the ROM path. Arguments specified at more specific levels (controller configuration) override those from more general levels (controller family). This allows fine-tuning of joystick thresholds, fuzz values, and other emulator parameters on a per-controller or per-game basis.

### 2.6.2 VICE Joystick Mapping (Generated)

Load!64 generates VJM (VICE Joystick Mapping) files at launch time based on the active controller configuration and launch configuration. These files map OS-level input events (button presses, axis movements) to C64 joystick pins or keyboard matrix positions. The VJM file format and SDL keyboard mapping details are documented in the VICE-Joystick-Mapping-File-Format and VICE-SDL-UK-Keyboard-Mapping-File wiki pages.


# 3. Glossary
| Name               | Definition |
|--------------------|------------|
| C64 Port           | The physical joystick socket on a Commodore 64. There are two ports: Port 1 and Port 2. Most single-player games expect the joystick to be plugged into Port 2 because Port 1 shares electrical connections with certain keyboard keys, which can cause conflicts. |
| Controller         | A real hardware input device held by the user, for example a Logitech F310 or Xbox controller. |
| Controller Labels  | A presentation layer mapping canonical logical controls, for example `button_south`, to display labels, for example "A". Used for configuration prompts and UI only. |
| D-Pad              | The directional pad on a controller, typically a cross-shaped button cluster used for directional input. Operating systems may expose it as either a hat control or as four separate buttons, but it always provides digital (on/off) input rather than analog values. |
| Device             | The software representation of a Controller as exposed by the operating system. A Device has a GUID, generates Events and is the unit configured by Load!64. |
| Device GUID        | A globally unique identifier reported by the input subsystem for a Device. Load!64 uses the full GUID as the stable identity key for a Device configuration file. |
| Device Index       | An integer assigned by a software layer when enumerating connected Devices. Device indices are session scoped and may change between restarts or connection order changes. |
| DirectInput        | A legacy Windows input API that defines how controllers report their button and axis events. Many controllers include a hardware switch to toggle between DirectInput mode (D mode) and XInput mode (X mode), which changes how the operating system sees the device. |
| Driver             | The operating system component that communicates with a Controller and exposes it as a Device. |
| Event              | A notification generated by a Device, such as a button press or axis movement. |
| Event Identifier   | The identifier for a specific control within a Device, for example button index, axis index or hat index. |
| Event Value        | The state carried by an Event, for example pressed or released, magnitude or direction. |
| Hat                | A type of input control, typically used for D-pads, that reports directional state. Operating systems expose hats with discrete directional values (up, down, left, right) rather than as continuous axes. Each hat is identified by a zero-based index. |
| Session            | The lifetime of a single process execution. |
| VICE               | The Versatile Commodore Emulator. |
| VICE Device Index  | The integer index VICE assigns to each detected Device at startup. |
| VJM                | A VICE Joystick Mapping file generated by Load!64. |
