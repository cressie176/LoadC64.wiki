# Load!64 Wiki

Welcome to the Load!64 wiki. Load!64 is a C64 game launcher and emulator frontend that simplifies controller configuration, game management, and VICE emulator integration.

## What is Load!64?

Load!64 addresses the complexity of bridging modern gaming controllers with C64 emulation. It provides:

- **Stable controller configuration** across reconnections and system restarts
- **Flexible game management** with support for multi-disk games, autosaves, and snapshots
- **Reusable configuration templates** through controller families and launch profiles
- **Predictable VICE integration** with automatic VJM file generation and argument merging

## Getting Started

1. **[Load!64 Configuration](Load64-Configuration)** - Configure VICE binaries and data directories
2. **[Controller Families](Controller-Families)** - Define reusable templates for controller brands or series
3. **[Controllers](Controllers)** - Set up specific controller devices
4. **[Games](Games)** - Add and configure games in your library
5. **[Profiles](Profiles)** - Create reusable launch configurations

## Core Concepts

### Configuration Architecture

Load!64 uses a [layered architecture](Architecture) to separate concerns:

- **Layer 1: Controller Hardware** - Physical buttons and controls
- **Layer 2: OS / Driver** - Device GUIDs, indices, and event streams
- **Layer 3: Load!64** - Canonical controls and game models
- **Layer 4: Emulator Integration** - VJM files and VICE command line arguments

This separation makes controller mappings predictable, portable, and maintainable.

### Configuration Files

- **[Game Configuration File](Game-Configuration-File)** - Game metadata, ports, controls, and cheats
- **[Launch Configuration File](Launch-Configuration-File)** - Control mappings, autosaves, and VICE arguments
- **[Library Configuration File](Library-Configuration-File)** - Library-wide game lists and metadata

### Game Features

- **[ROMs](ROMs)** - Multi-disk game support with runtime swapping
- **[Media](Media)** - Screenshots, videos, and game artwork
- **[Snapshots](Snapshots)** - Autosave, quickstart, and manual save states
- **[Session](Session)** - Runtime game state and configuration
- **[State](State)** - Persistent application state across launches

### Tools & Utilities

- **[VICE TCP Monitor](VICE-TCP-Monitor)** - Runtime control and debugging
- **[Audit](Audit)** - Validate configuration and detect issues
- **[Glossary](Glossary)** - Common terms and definitions

## Appendix

- **[Duration Formats](Duration-Formats)** - Time format specifications for autosaves
- **[Slugs](Slugs)** - Naming conventions for files and directories
- **[VICE Joystick Mapping File](VICE-Joystick-Mapping-File)** - VJM file format reference
- **[VICE SDL UK Keyboard Mapping File](VICE-SDL-UK-Keyboard-Mapping-File)** - Keyboard mapping details

## Need Help?

- Check the [Glossary](Glossary) for term definitions
- Review [Architecture](Architecture) for design principles
- See the [Audit](Audit) page for troubleshooting configuration issues
