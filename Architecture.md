## 1. Layered Model

LoadC64's architecture addresses several challenges when bridging modern hardware with VICE emulation:

**Controllers** span hardware, operating systems, input APIs and the emulator. A single controller can be reported under different names, present different button semantics depending on hardware switches, and receive different device indices based on connection order. For example, the Logitech F310 is often detected as "Logitech Dual Action" and includes an X/D hardware switch that changes its behavior between XInput and DirectInput modes.

**Games** require stable configuration across launches. Control schemes vary between titles — some games use Commodore-specific keys such as `RUN/STOP`, `RESTORE`, or `C=` that have no direct equivalent on a modern keyboard and must be remapped. Most games use joystick ports, but which port a game expects (port 1 or port 2, or both for two-player games) varies and must be recorded per game. Multi-disk games require disks to be swapped during play, and not always in a fixed sequential order — the required disk may depend on in-game choices.

**Emulator integration** must map modern inputs to C64 hardware. VICE assigns device indices at startup in its own enumeration order, requires VJM files for joystick mappings, and accepts numerous command-line arguments that affect behavior.

**Configuration reuse** reduces duplication through templates and overrides. Controller families provide default mappings for brands or series that individual controllers can override. Profiles define reusable launch settings (autosave schedules, control mappings, VICE arguments) that multiple games can reference and selectively override.

LoadC64 separates these concerns through a layered architecture that makes configuration deterministic, portable and maintainable.

| Layer | Name                    | Description                                                                                                               |
|-------|-------------------------|---------------------------------------------------------------------------------------------------------------------------|
| 1     | Controller Hardware     | The real controller held by the user, with physical buttons, sticks and triggers generating electrical signals.           |
| 2     | OS / Driver             | The OS abstraction of a Controller, exposing a GUID, a session scoped Device index and a stream of input events.          |
| 3     | LoadC64                 | Defines the stable, emulator-independent representation of a Device, mapping raw event identifiers to canonical controls. |
| 4     | Emulator Integration    | Converts LoadC64's canonical controls into emulator specific configuration such as VJM files and emulator Device indices. |

The layered model separates concerns that are often conflated in controller handling: physical hardware, operating system abstractions, application-level modelling and emulator configuration. Each layer has a clearly defined responsibility and a well-understood source of truth for its data.

Without these boundaries, concepts bleed into one another. Device indices get treated as stable identifiers. Physical button labels are confused with logical intent. Emulator specific configuration leaks into core application logic. The result is fragile mappings that change when controllers are reconnected, appear on the wrong C64 port, or require constant manual reconfiguration.

By defining explicit layers, LoadC64 can anchor identity at the correct level (the Device GUID in the OS layer), normalise intent at the application layer using canonical logical controls, and isolate emulator specific behaviour at the integration layer. This makes joystick mappings predictable, portable and maintainable, rather than incidental side effects of connection order and platform quirks.

## 2. Controller Configuration Flow

The following diagram illustrates how physical button presses map through all four layers.

```
Controller Button => Canonical Control                   Game Control => Canonical Control
┌─────────────────────────────────────────────────┐      ┌─────────────────────────────────────────┐
│ Layer 1: Controller Hardware                    │      │ Layer 3: LoadC64 — Game Model           │
│                                                 │      │                                         │
│ Physical button "A"                             │      │ GameControl                             │
│ Physical button "X"                             │      │   joystick_action = "fire"              │
└────────────────────────┬────────────────────────┘      │   description = "Attack"                │
                         │                               │                                         │
                         ▼                               │ GameControl                             │
┌─────────────────────────────────────────────────┐      │   system_key = "space"                  │
│ Layer 2: OS / Driver                            │      │   description = "Pick Up / Drop"        │
│                                                 │      └────────────────────┬────────────────────┘
│ Device GUID: 030000005e040000...                │                           │
│ Device Index: 0                                 │                           │
│ Device Name: Logitech Dual Action               │                           │
│ Event: button_<n>                               │                           │
└────────────────────────┬────────────────────────┘                           ▼
                         │                               ┌─────────────────────────────────────────┐
                         ▼                               │ Layer 3: LoadC64 — Launch Configuration │
┌─────────────────────────────────────────────────┐      │                                         │
│ Session Context (runtime state)                 │      │ ControlAssignment                       │
│                                                 │      │   canonical_name = "button_south"       │
│ Player 1 Controller: 030000005e040000...        │      │   GameControl (fire)                    │
└────────────────────────┬────────────────────────┘      │                                         │
                         │                               │ ControlAssignment                       │
                         ▼                               │   canonical_name = "button_west"        │
┌─────────────────────────────────────────────────┐      │   GameControl (space)                   │
│ Layer 3: LoadC64 — Controller Model             │      └────────────────────┬────────────────────┘
│                                                 │                           │
│ ControllerControl                               │                           │
│   name = "A"                                    │                           │
│   canonical_name = "button_south"               │                           │
│   event = "button_0"                            │                           │
│                                                 │                           │
│ ControllerControl                               │                           │
│   name = "X"                                    │                           │
│   canonical_name = "button_west"                │                           │
│   event = "button_1"                            │                           │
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
                          │ │ │ │ └─┴───── row 7, col 4 (space)               │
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

\* VICE assigns Device indices at startup based on its own enumeration order, which is not guaranteed to align with OS Device Index order. When multiple controllers are connected, LoadC64 cannot deterministically predict which VICE Device Index each controller will receive. LoadC64 makes an educated guess and provides a swap button to correct port assignments if the guess is incorrect. For single-player games, connect only one controller to avoid this issue.

## 3. Controller Hardware Layer

A Controller is real hardware containing:

  - Face buttons
  - D-pad
  - Shoulder buttons
  - Trigger buttons
  - Thumbsticks
  - Start / Select buttons
  - Optional hardware mode switches

No GUIDs, Device indices or Event identifiers exist here.

## 4. OS / Driver Layer

Introduces:

  - GUID (e.g. 030000005e040000...)
  - Index (e.g. 0)
  - Name (e.g. Logitech Dual Action)
  - Events (e.g. button_0)

At the OS or driver layer, each connected controller is exposed with a session scoped device index, a hardware identifier such as a GUID or VID and PID derived value, a human readable name, and a set of input events such as button_0, axis_1 or hat_0. The device index is assigned at enumeration time and may change between runs or if devices are reconnected. The hardware identifier is generally stable for a given physical device and input mode, but can differ across operating systems, driver stacks or controller modes, for example XInput versus DirectInput or USB versus Bluetooth. Event identifiers are typically stable within a specific device and mode, but they reflect how the driver exposes the device rather than a universal physical truth, so they should be treated as reliable within a chosen mode and environment rather than globally immutable.

### 4.1. Events
- button_&lt;n&gt;
- axis_&lt;n&gt;
- hat_&lt;n&gt;_up
- hat_&lt;n&gt;_down
- hat_&lt;n&gt;_left
- hat_&lt;n&gt;_right

### 4.2. The D-Pad
Operating systems expose the directional pad in different ways depending on the controller and driver. Some expose it as a hat control with four directional values (hat_0_up, hat_0_down, hat_0_left, hat_0_right), while others expose it as four independent digital buttons (button_&lt;n&gt;). Both representations produce discrete pressed and released states rather than continuous analog values, reflecting the D-pad's digital nature.

LoadC64 treats the D-pad conceptually as four discrete directional inputs, mapping whichever OS event identifiers are present (hat or button based) onto the canonical controls: dpad_up, dpad_down, dpad_left and dpad_right. This abstraction allows consistent handling regardless of how the underlying operating system chooses to expose the hardware.

### 4.3. Thumbsticks
Unlike buttons that emit discrete on or off signals, an analog thumbstick comprises two independent axes: one for horizontal movement (X) and one for vertical movement (Y). Each axis reports continuous positional data rather than a binary state. Each axis produces a signed value centered around zero. Zero represents the neutral resting position, while the positive and negative extremes represent full deflection in opposite directions. For example, the X axis might report -1.0 for full left, 0.0 for center, and +1.0 for full right.

LoadC64 models these inputs as separate axis_&lt;n&gt; events, each carrying both an identifier and a positive or negative magnitude. This preserves the analog nature of thumbstick input, allowing games or emulator configurations to interpret the degree of deflection rather than treating them as simple directional button presses.

### 4.4. Axis Processing

Thumbstick axes report continuous analog values, but practical use requires processing:

- **Deadzones**: A small region around the center position (zero) where input is ignored, preventing drift from worn or imprecise hardware.
- **Thresholds**: When mapping analog axes to digital directions (e.g., "up"/"down"), LoadC64 applies a configurable threshold to determine when the axis value is significant enough to register as directional input.
- **Inversion**: Some devices report axis directions inverted relative to expected behavior. Per-device configuration may specify axis inversion when needed.

These parameters can be configured via VICE command line arguments (e.g., `-joythreshold`, `-joyfuzz`) in controller family or controller configuration files.

## 5. LoadC64 Layer

LoadC64 is responsible for the stable, emulator-independent representation of both controllers and games.

**Controllers** are modelled through [Controller Families](Controller-Families) and [Controllers](Controllers). A controller family defines the canonical button names and OS event identifiers for a brand or series. Individual controllers can override specific events where the driver reports them differently. LoadC64 uses a fixed set of [canonical control names](Controller-Control-Assignments#2-canonical-control-names) to represent controller inputs in an emulator-independent way.

**Games** are modelled through [Games](Games), [Game Controls](Game-Controls), and [Launch Configurations](Launch-Configuration). A game's controls are defined as either joystick actions (e.g. `fire`, `up`) or system keys (e.g. `f1`, `space`). Players define which joystick ports a game uses. [Controller Control Assignments](Controller-Control-Assignments) map canonical controller buttons to game controls, allowing the same physical button to mean different things in different games.

**Profiles** define reusable launch settings — autosave schedules, VICE arguments, key remappings, environment variables, and controller assignments — that can be shared across multiple games. See [Profiles](Profiles) for details. A [Launch Configuration](Launch-Configuration) ties everything together for a specific game, referencing profiles and defining any game-specific overrides.

## 6. Emulator Integration Layer

The Emulator Integration Layer translates LoadC64's canonical representation into VICE-specific configuration. At startup, VICE enumerates connected Devices and assigns each a VICE Device Index. LoadC64 generates VJM files that map OS-level events to C64 joystick or keyboard inputs, then passes these to VICE along with command line arguments that specify which VICE Device Index should control which C64 Port (Port 1 or Port 2). This layer isolates emulator specific details from the rest of the application.

### 6.1. Port Assignment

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

### 6.2. VICE Command Line Arguments

VICE command line arguments (excluding joydev and joymap) can be specified on profiles and launch configurations. When launching VICE, LoadC64 combines arguments from all applicable sources along with the ROM path. See [VICE Arguments](Vice-Arguments) for merging rules.

### 6.3. VICE Joystick Mapping (Generated)

LoadC64 generates VJM (VICE Joystick Mapping) files at launch time based on the active controller configuration and launch configuration. These files map OS-level input events (button presses, axis movements) to C64 joystick pins or keyboard matrix positions. The VJM file format and SDL keyboard mapping details are documented in the [VICE Joystick Mapping File](VICE-Joystick-Mapping-File) and [VICE SDL UK Keyboard Mapping File](VICE-SDL-UK-Keyboard-Mapping-File) wiki pages.

### 6.4. Key Remapping

Some games use Commodore-specific keys (`RUN/STOP`, `RESTORE`, `C=`) or unconventional key bindings that are awkward on a modern keyboard. LoadC64 generates a keyboard mapping file (`.kvm`) at launch time to remap host keys to system keys as defined in the game's [Key Mappings](Key-Mappings). This allows, for example, `Escape` to act as `RUN/STOP` or `Left Arrow` to act as `CRSR LEFT` without the user having to reconfigure VICE manually.

### 6.5. Disk Swapping

Multi-disk games require the user to swap disks during play. LoadC64 exposes a disk swap option in the UI during an active session, allowing the user to select the next disk from the game's ROM list via the [VICE TCP Monitor](VICE-TCP-Monitor). The order is not assumed to be sequential — the user chooses which disk to attach based on what the game requests.
