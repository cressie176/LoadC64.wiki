## Overview

Game list navigation defines how the user moves through games on the Game Carousel and compilation screens (Compilation Details, Compilation Membership). The two contexts share most navigation behaviours but differ in layout — the carousel scrolls horizontally, compilation screens scroll vertically.

## Game Navigation

### Carousel (horizontal)

| Controller            | Keyboard    | Behaviour                                                    |
|-----------------------|-------------|--------------------------------------------------------------|
| D-Pad Left            | Left Arrow  | Move to previous game                                        |
| D-Pad Right           | Right Arrow | Move to next game                                            |
| Left Thumbstick Left  | —           | Move to previous game; speed proportional to axis deflection |
| Left Thumbstick Right | —           | Move to next game; speed proportional to axis deflection     |

### Compilation screens (vertical)

| Controller  | Keyboard   | Behaviour             |
|-------------|------------|-----------------------|
| D-Pad Up    | Up Arrow   | Move to previous game |
| D-Pad Down  | Down Arrow | Move to next game     |

## Section Navigation

Games are grouped into sections by the first character of their sort title: `0–9`, then `A` through `Z`.

| Controller     | Keyboard  | Behaviour                                                  |
|----------------|-----------|------------------------------------------------------------|
| Left Shoulder  | Page Up   | Jump to first game in the previous section                 |
| Right Shoulder | Page Down | Jump to first game in the next section                     |

Single character keys jump directly to a section:

| Keyboard | Behaviour                                                   |
|----------|-------------------------------------------------------------|
| A–Z      | Jump to first game whose sort title starts with that letter |
| 0–9      | Jump to first game whose sort title starts with that digit  |

## Thumbstick Speed Scaling

Left thumbstick navigation scales with axis deflection:

- Small deflection — slow, one game at a time
- Full deflection — fast continuous scroll

This allows both precise single-step movement and rapid traversal of large libraries without requiring multiple button presses.

## Context Summary

| Feature            | Carousel | Compilation |
|--------------------|----------|-------------|
| D-Pad Left / Right | Game     | —           |
| D-Pad Up / Down    | Section  | Game        |
| Left Thumbstick    | Game     | —           |
| Shoulder / Page    | Section  | Section     |
| A–Z / 0–9 jump     | ✓        | ✓           |
