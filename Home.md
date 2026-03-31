# Load!64 Wiki

Welcome to the Load!64 wiki. Load!64 is a C64 game launcher and emulator frontend that simplifies controller configuration, game management, and VICE emulator integration.

## What is Load!64?

Load!64 addresses the complexity of bridging modern gaming controllers with C64 emulation. It provides:

- **Stable controller configuration** across reconnections and system restarts
- **Flexible game management** with support for multi-disk games and snapshots
- **Reusable configuration templates** through controller families and launch profiles
- **Predictable VICE integration** with automatic VJM file generation and argument merging

## Getting Started

1. **[Load!64 Configuration](Load64-Configuration)** - Configure VICE binaries and data directories
2. **[Controller Families](Controller-Families)** - Define reusable templates for controller brands or series
3. **[Controllers](Controllers)** - Set up specific controller devices
4. **[Controller Controls](Controller-Controls)** - Button and axis mappings for controller families and controllers
5. **[Games](Games)** - Add and configure games in your library

## Core Concepts

### Configuration Architecture

Load!64 uses a [layered architecture](Architecture) to separate concerns:

- **Layer 1: Controller Hardware** - Physical buttons and controls
- **Layer 2: OS / Driver** - Device GUIDs, indices, and event streams
- **Layer 3: Load!64** - Canonical controls and game models
- **Layer 4: Emulator Integration** - VJM files and VICE command line arguments

This separation makes controller mappings predictable, portable, and maintainable.

### Game Features

- **[Machines](Machines)** - Supported Commodore platforms and VICE binaries
- **[Games](Games)** - Game library entries with metadata, media, and launch configuration
- **[ROMs](ROMs)** - ROM sets and multi-disk support with runtime swapping
- **[Media](Media)** - Screenshots and game artwork
- **[Snapshots](Snapshots)** - Quickstart and manual snapshots

### Controls & Configuration

- **[Game Controls](Game-Controls)** - Named inputs a game exposes for controller mapping
- **[Player Controls](Player-Controls)** - Assignment of game controls to players and joystick ports
- **[Control Assignments](Control-Assignments)** - Physical controller button bindings for game and player controls
- **[Profiles](Profiles)** - Reusable launch configuration shared across games
- **[Launch Configuration](Launch-Configuration)** - Per-game emulator settings, controller assignments, and VICE arguments
- **[VICE Arguments](Vice-Arguments)** - VICE command line arguments defined on profiles and launch configurations
- **[Key Mappings](Key-Mappings)** - Host keyboard key remappings for profiles and launch configurations
- **[Environment Variables](Environment-Variables)** - OS environment variables set when launching VICE

### External Data

- **[Third-Party Games](Third-Party-Games)** - External IDs linking games to sources such as GameBase64
- **[Session](Session)** - Runtime game state and configuration
- **[State](State)** - Persistent application state across launches

## Appendix

- **[Duration Formats](Duration-Formats)** - Time format specifications for snapshot schedules
- **[VICE Joystick Mapping File](VICE-Joystick-Mapping-File)** - VJM file format reference
- **[VICE SDL UK Keyboard Mapping File](VICE-SDL-UK-Keyboard-Mapping-File)** - Keyboard mapping details
- **[Glossary](Glossary)** - Common terms and definitions
- **[User Experience](User-Experience)** - UI design principles and screen layouts
