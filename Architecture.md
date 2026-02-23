## 1. Introduction

Load!64's architecture addresses several challenges when bridging modern hardware with VICE emulation:

**Controllers** span hardware, operating systems, input APIs and the emulator. A single controller can be reported under different names, present different button semantics depending on hardware switches, and receive different device indices based on connection order. For example, the Logitech F310 is often detected as "Logitech Dual Action" and includes an X/D hardware switch that changes its behavior between XInput and DirectInput modes.

**Games** require stable configuration across launches. Control schemes vary between titles, multi-disk games need predictable ROM ordering, and users expect saved states and autosave schedules to persist reliably.

**Emulator integration** must map modern inputs to C64 hardware. VICE assigns device indices at startup in its own enumeration order, requires VJM files for joystick mappings, and accepts numerous command-line arguments that affect behavior.

**Configuration reuse** reduces duplication through templates and overrides. Controller families provide default mappings for brands or series that individual controllers can override. Profiles define reusable launch settings (autosave schedules, control mappings, VICE arguments) that multiple games can reference and selectively override.

Load!64 separates these concerns through a layered architecture that makes configuration deterministic, portable and maintainable. See [Data Directory](Data-Directory) for the complete directory structure.

## 2. Layered Model

| Layer | Name                          | Description |
|-------|------------------------------|------------|
| 1     | Controller Hardware          | The real controller held by the user, with physical buttons, sticks and triggers generating electrical signals. |
| 2     | OS / Driver                  | The OS abstraction of a Controller, exposing a GUID, a session scoped Device index and a stream of input events. |
| 3     | Load!64                      | Defines the stable, emulator-independent representation of a Device, mapping raw event identifiers to canonical controls. |
| 4     | Emulator Integration         | Converts Load!64’s canonical controls into emulator specific configuration such as VJM files and emulator Device indices. |

The layered model separates concerns that are often conflated in controller handling: physical hardware, operating system abstractions, application-level modelling and emulator configuration. Each layer has a clearly defined responsibility and a well-understood source of truth for its data.

Without these boundaries, concepts bleed into one another. Device indices get treated as stable identifiers. Physical button labels are confused with logical intent. Emulator specific configuration leaks into core application logic. The result is fragile mappings that change when controllers are reconnected, appear on the wrong C64 port, or require constant manual reconfiguration.

By defining explicit layers, Load!64 can anchor identity at the correct level (the Device GUID in the OS layer), normalise intent at the application layer using canonical logical controls, and isolate emulator specific behaviour at the integration layer. This makes joystick mappings predictable, portable and maintainable, rather than incidental side effects of connection order and platform quirks.

### 2.1. Configuration Flow

The following diagram illustrates how physical button presses map through all four layers.

```
Controller Button => Canonical Control                   Game Control => Canonical Control
┌─────────────────────────────────────────────────┐      ┌─────────────────────────────────────────┐
│ Layer 1: Controller Hardware                    │      │ Layer 3: Load!64 — Game Model           │
│                                                 │      │                                         │
│ Physical button "A"                             │      │ # games/atic-atac--28373/game.toml      │
│ Physical button "X"                             │      │                                         │
└────────────────────────┬────────────────────────┘      │ [[ports]]                               │
                         │                               │ id = 2                                  │
                         ▼                               │ player = 1                              │
┌─────────────────────────────────────────────────┐      │                                         │
│ Layer 2: OS / Driver                            │      │ [[controls]]                            │
│                                                 │      │ id = "fire"                             │
│ Device GUID: 030000005e040000...                │      │ label = "Fire"                          │
│ Device Index: 0                                 │      │                                         │
│ Device Name: Logitech Dual Action               │      │ [[controls]]                            │
│ Event: button_<n>                               │      │ id = "space"                            │
└────────────────────────┬────────────────────────┘      │ alias = "pick_up"                       │
                         │                               │ label = "Pick Up / Drop"                │
                         ▼                               └────────────────────┬────────────────────┘
┌─────────────────────────────────────────────────┐                           │
│ Session Context (runtime state)                 │                           │
│                                                 │                           │
│ Player 1 Controller: 030000005e040000...        │                           │
└────────────────────────┬────────────────────────┘                           │
                         │                                                    │
                         ▼                                                    ▼
┌─────────────────────────────────────────────────┐      ┌─────────────────────────────────────────┐
│ Layer 3: Load!64 — Controller Model             │      │ Layer 3: Load!64 — Launch Configuration │
│                                                 │      │                                         │
│ # controller-families/logitech.toml             │      │ # games/atic-atac--28373/launch.toml    │
│ # controllers/logitech-dual-action--<guid>.toml │      │                                         │
│                                                 │      │ [[controls]]                            │
│ [[controls]]                                    │      │ button_south = "fire"                   │
│ control_name = "A"                              │      │ button_west = "pick_up"                 │
│ canonical_name = "button_south"                 │      └────────────────────┬────────────────────┘
│ event = "button_0"                              │                           │
│                                                 │                           │
│ [[controls]]                                    │                           │
│ control_name = "X"                              │                           │
│ canonical_name = "button_west"                  │                           │
│ event = "button_1"                              │                           │
└─────────────────────────┬───────────────────────┘                           │
                          │                                                   │
                          │                                                   │
                          └─────────────────────────┬─────────────────────────┘
                                                    │
                                                    ▼
                          ┌───────────────────────────────────────────────────┐
                          │ Layer 4: VJM Generation                           │
                          │                                                   │
                          │ 0 1 0 1 16                                        │
                          │ │ │ │ │ └───── pin 16 (fire)                      │
                          │ │ │ │ └─────── action 1 (joystick)                │
                          │ │ │ └───────── button index 0 (OS button_0)       │
                          │ │ └─────────── input type 1 (button)              │
                          │ └───────────── VICE Device Index 0                │
                          │                                                   │
                          │ 0 1 1 2 7 4                                       │
                          │ │ │ │ └─┴─── row 7, col 4 (space)                 │
                          │ │ │ │ └─────── action 2 (keyboard)                │
                          │ │ │ └───────── button index 1 (OS button_1)       │
                          │ │ └─────────── input type 1 (button)              │
                          │ └───────────── VICE Device Index 0                │
                          └─────────────────────────┬─────────────────────────┘
                                                    │ 
                                                    ▼
       ┌──────────────────────────────────────────────────────────────────────────────────────────┐
       │ Layer 4: VICE CLI*                                                                       │
       │                                                                                          │
       │ x64sc -joydev1 0 -joydev2 4 -joymap generated.vjm games/atic-atac--28373/roms/disk1.d64  │
       └──────────────────────────────────────────────────────────────────────────────────────────┘
```

\* VICE assigns Device indices at startup based on its own enumeration order, which is not guaranteed to align with OS Device Index order. When multiple controllers are connected, Load!64 cannot deterministically predict which VICE Device Index each controller will receive. Load!64 makes an educated guess and provides a swap button to correct port assignments if the guess is incorrect. For single-player games, connect only one controller to avoid this issue.

### 2.2. Controller Hardware Layer

A Controller is real hardware containing:

  - Face buttons
  - D-pad
  - Shoulder buttons
  - Trigger buttons
  - Thumbsticks
  - Start / Select buttons
  - Optional hardware mode switches

No GUIDs, Device indices or Event identifiers exist here.

### 2.3. OS / Driver Layer

Introduces:

  - GUID (e.g. 030000005e040000...)
  - Index (e.g. 0)
  - Name (e.g. Logitech Dual Action)
  - Events (e.g. button_0)

At the OS or driver layer, each connected controller is exposed with a session scoped device index, a hardware identifier such as a GUID or VID and PID derived value, a human readable name, and a set of input events such as button_0, axis_1 or hat_0. The device index is assigned at enumeration time and may change between runs or if devices are reconnected. The hardware identifier is generally stable for a given physical device and input mode, but can differ across operating systems, driver stacks or controller modes, for example XInput versus DirectInput or USB versus Bluetooth. Event identifiers are typically stable within a specific device and mode, but they reflect how the driver exposes the device rather than a universal physical truth, so they should be treated as reliable within a chosen mode and environment rather than globally immutable.

#### 2.3.1. Events
- button_&lt;n&gt;
- axis_&lt;n&gt;
- hat_&lt;n&gt;_up
- hat_&lt;n&gt;_down
- hat_&lt;n&gt;_left
- hat_&lt;n&gt;_right

#### 2.3.2. The D-Pad
Operating systems expose the directional pad in different ways depending on the controller and driver. Some expose it as a hat control with four directional values (hat_0_up, hat_0_down, hat_0_left, hat_0_right), while others expose it as four independent digital buttons (button_&lt;n&gt;). Both representations produce discrete pressed and released states rather than continuous analog values, reflecting the D-pad's digital nature.

Load!64 treats the D-pad conceptually as four discrete directional inputs, mapping whichever OS event identifiers are present (hat or button based) onto the canonical controls: dpad_up, dpad_down, dpad_left and dpad_right. This abstraction allows consistent handling regardless of how the underlying operating system chooses to expose the hardware.

#### 2.3.3. Thumbsticks
Unlike buttons that emit discrete on or off signals, an analog thumbstick comprises two independent axes: one for horizontal movement (X) and one for vertical movement (Y). Each axis reports continuous positional data rather than a binary state. Each axis produces a signed value centered around zero. Zero represents the neutral resting position, while the positive and negative extremes represent full deflection in opposite directions. For example, the X axis might report -1.0 for full left, 0.0 for center, and +1.0 for full right.

Load!64 models these inputs as separate axis_&lt;n&gt; events, each carrying both an identifier and a positive or negative magnitude. This preserves the analog nature of thumbstick input, allowing games or emulator configurations to interpret the degree of deflection rather than treating them as simple directional button presses.

#### 2.3.4. Axis Processing

Thumbstick axes report continuous analog values, but practical use requires processing:

- **Deadzones**: A small region around the center position (zero) where input is ignored, preventing drift from worn or imprecise hardware.
- **Thresholds**: When mapping analog axes to digital directions (e.g., "up"/"down"), Load!64 applies a configurable threshold to determine when the axis value is significant enough to register as directional input.
- **Inversion**: Some devices report axis directions inverted relative to expected behavior. Per-device configuration may specify axis inversion when needed.

These parameters can be configured via VICE command line arguments (e.g., `-joythreshold`, `-joyfuzz`) in controller family or controller configuration files.

### 2.4. Load!64 Layer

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

#### 2.4.1. Controller Families

See [Controller Families](Controller-Families) for detailed information.

#### 2.4.2. Controller Configuration

See [Controller Configuration](Controller-Configuration) for detailed information.

#### 2.4.3. Game Configuration

Game configuration defines which C64 ports are used by a game and which controls are available for each port. Games specify controls using canonical control names (e.g., fire, space) that can be mapped to physical controller inputs via the launch configuration. See [Game Configuration File](Games#game-configuration-file) for details.

#### 2.4.4. Launch Configuration

Launch configuration maps game-specific controls to canonical controls for each player. This allows the same controller to behave differently depending on the game's control scheme. For example, button_south might map to "fire" in one game and "jump" in another. See [Launch Configuration File](Games#launch-configuration-file) for details.

### 2.5. Emulator Integration Layer

The Emulator Integration Layer translates Load!64's canonical representation into VICE-specific configuration. At startup, VICE enumerates connected Devices and assigns each a VICE Device Index. Load!64 generates VJM files that map OS-level events to C64 joystick or keyboard inputs, then passes these to VICE along with command line arguments that specify which VICE Device Index should control which C64 Port (Port 1 or Port 2). This layer isolates emulator specific details from the rest of the application.

#### 2.5.1. Port Assignment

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

JoyDevice numeric values shown above are macOS-specific (SDL). VICE JoyDevice mappings vary by platform. See the VICE documentation for `-joydev1` and `-joydev2` command line options for platform-specific values.

#### 2.5.2. VICE Command Line Arguments

VICE command line arguments (excluding joydev and joymap) can be specified at multiple levels (controller family, controller configuration, profiles, and launch configuration). When launching VICE, Load!64 combines arguments from all applicable sources along with the ROM path. Arguments specified at more specific levels (controller configuration) override those from more general levels (controller family). This allows fine-tuning of joystick thresholds, fuzz values, and other emulator parameters on a per-controller or per-game basis.

#### 2.5.3. VICE Joystick Mapping (Generated)

Load!64 generates VJM (VICE Joystick Mapping) files at launch time based on the active controller configuration and launch configuration. These files map OS-level input events (button presses, axis movements) to C64 joystick pins or keyboard matrix positions. The VJM file format and SDL keyboard mapping details are documented in the [VICE Joystick Mapping File](VICE-Joystick-Mapping-File) and [VICE SDL UK Keyboard Mapping File](VICE-SDL-UK-Keyboard-Mapping-File) wiki pages.
