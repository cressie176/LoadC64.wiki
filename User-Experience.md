# User Experience

Load!64 is designed for controller-first interaction on media PCs where keyboard access may be inconvenient. The interface prioritizes simplicity, clarity, and predictable navigation.

## UX Documentation

### Principles

- **[UX Principles](ux-principles)** - General user experience principles and standards that apply across all Load!64 screens

### Screen Designs

- **[Game Carousel Screen](ux-screens-game-carousel-screen)** - Primary library browsing screen with fast browsing, direct launch, and list management
- **[Game Details Screen](ux-screens-game-details-screen)** - View game information and choose how to start a selected game (ROM, Quickstart, saves, or view controls)
- **[Now Playing Screen](ux-screens-now-playing-screen)** - In-session overlay for managing the running game (swap disks/ports, screenshots, snapshots)

## Design Philosophy

Load!64 aims for simplicity over feature density. Unlike launchers such as LaunchBox or RetroArch, Load!64 focuses on:

- **Single focus region** - Only one interactive area per screen at any time
- **Controller-first** - No mouse cursor, all actions accessible via controller
- **Clear error messaging** - Actionable feedback in consistent locations
- **Structural stability** - Layouts remain predictable across states
- **Minimal complexity** - Features are added only when clearly necessary

The UI framework is built on Rust's iced library, which provides a solid foundation while maintaining performance and reliability.
