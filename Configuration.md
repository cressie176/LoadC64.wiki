## 1. Data Directory Structure

The Load64 data directory contains the following structure:

    Load64/
    ├── load64.toml
    ├── cache/
    │   ├── library.data
    │   └── library-index.toml
    ├── controllers/
    ├── games/
    ├── profiles/
    └── state/
        └── state.toml        

## 2. Initialisation

On application startup Load64 behaves as follows:

1. Validates the data directory structure. If the structure is missing or invalid:
   - Creates or repairs the directory structure
2. Validates the load64.toml file. If the file is missing or invalid:
   - Asks the user for any missing configuration.
   - Persists captured configuration to load64.toml.
3. Indexes the game library.
4. Loads the game library data from the cache. If the cache is stale, missing or invalid:
   - Audits the game library and caches it

## 3. load64.toml

Location: `<data-dir>/load.toml`</br>
Purpose: Defines the user configurable application and emulator settings required to run Load64.</br>

| Name             | Type   | Required | Notes                                                                 |
|------------------|--------|----------|-----------------------------------------------------------------------|
| vice_x64sc_path  | string | yes      | Absolute path to the VICE x64sc binary.                               |
| log_level        | string | no       | One of: `trace`, `debug`, `info`, `warn`, `error`                     |
| log_file         | string | no       | An absolute or relative file path for capturing log output            |

#### Example:

```toml
# VICE binaries
vice_x64sc_path = "/Applications/VICE/bin/x64sc"

# Logging
log_level = "debug"
log_file  = "debug.log"
```

## 4. Cache

### library.data

Location: `<data-dir>/cache/library.data`</br>
Purpose: Stores the serialised, derived in memory library model used at runtime for fast startup and querying.</br>

Load64 caches the game library data from `library.data` for faster start-up. `library.data` is an internal, versioned binary representation of the fully resolved library model.

### library-index.toml

Location: `<data-dir>/cache/library-index.toml`</br>
Purpose: Contains the deterministic fingerprint of library input files used to determine whether the cached library remains valid.</br>

| Name            | Type   | Required | Notes                                                                 |
|-----------------|--------|----------|-----------------------------------------------------------------------|
| version         | integer| yes      | Cache index schema version. Increment if the algorithm changes.       |
| hash_algorithm  | string | yes      | Hash algorithm used to compute the digest, e.g. `blake3`.             |
| digest          | string | yes      | Lowercase hexadecimal hash of the canonical input byte sequence.      |

The cache index is generated using the following process:

1. Enumerate the following files:

    - `load64.toml`
    - `games/*/game.toml`
    - `games/*/library.toml`
    - `games/*/roms/*`
    - `games/*/media/*`

2. Record each files path, size and mtime.
3. Sort the file records by `path` in ascending lexicographic order.
4. Build canonical string in the format `<path>\0<size>\0<mtime>\n`
5. Compute a blake3 hash of the resulting byte sequence.
6. Convert the hash to a lowercase hexadecimal string
7. Persist the algorithm version, hash algorithm used and digest

#### Example:

```toml
version = 1
hash_algorithm = "blake3"
digest = "6d3a2f0f0d7f2e0f9c1a9f6f6f2b5c3b0d9e4a0a2f4b1c8e3a9d2b1c0e7f1234"
```

## 5. State

Location: `<data-dir>/state/state.toml`</br>
Purpose: Contains application state.</br>

| Name                  | Type     | Required | Notes                                                                 |
|-----------------------|----------|----------|-----------------------------------------------------------------------|
| last_game_id          | integer  | no       | GameBase id of the last successfully launched game.                   |
| last_window_width     | integer  | no       | Last window width in pixels.                                          |
| last_window_height    | integer  | no       | Last window height in pixels.                                         |

## 6. Profiles

Directory: `profiles/<profile name>`
File: profile.toml

  - Profile name
  - Joystick configuration
  - VICE arguments

See the Games section for format specifics

The joysticks subdirectory contains joystick mappings. E.g.

    └── profiles/
        ├── default/
        │   ├── profile.toml
        │   └── joysticks/
        │       ├── competition-pro.vjm    
        │       └── logitech-f310.vjm
        └── shumps/
            ├── profile.toml
            └── joysticks/
                ├── competition-pro.vjm    
                └── logitech-f310.vjm

## 7. Games

Games reside in `games/<slug>--<id>/` which contains the following structure

    └── games/
        └── <slug>--<id>/
            ├── game.toml
            ├── launch.toml    
            ├── library.toml
            ├── media/
            ├── roms/
            ├── snapshots/
            └── joysticks/

Slugs are intended to be stable, human readable identifiers derived from the title. They are not required to be globally unique, but the combination of slug and id must uniquely identify a game within a library.

The <slug> directory name must conform to the following pattern:

  - Lowercase ASCII letters a to z
  - Digits 0 to 9
  - Hyphen character
  - Must not begin or end with a hyphen
  - Must not contain consecutive hyphens.

The id field is required and must be the numeric GameBase identifier for the title.

### 7.1. game.toml (required)

Purpose: Provides game metadata

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Required</th>
      <th>Example</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>yes</td>
      <td>12345</td>
      <td>ID for the game. Must be unique within the library.</td>
    </tr>
    <tr>
      <td>title</td>
      <td>string</td>
      <td>yes</td>
      <td>"Wizball"</td>
      <td>Display title shown in the UI.</td>
    </tr>
    <tr>
      <td>publisher</td>
      <td>string</td>
      <td>no</td>
      <td>"Ocean Software"</td>
      <td>Name of the publishing company.</td>
    </tr>
    <tr>
      <td>year</td>
      <td>integer</td>
      <td>no</td>
      <td>1987</td>
      <td>Original release year.</td>
    </tr>
    <tr>
      <td>genre</td>
      <td>string</td>
      <td>no</td>
      <td>"Shooter"</td>
      <td>Primary genre classification.</td>
    </tr>
    <tr>
      <td>notes</td>
      <td>string</td>
      <td>no</td>
      <td>"Side-scrolling shooter designed by Sensible Software."</td>
      <td>Free-form descriptive notes displayed in the game details view.</td>
    </tr>
  </tbody>
</table>

### 7.2 launch.toml (optional)

Purpose: Defines VICE arguments and ROM order for multidisk games

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Required</th>
      <th>Example</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>profiles</td>
      <td>string array</td>
      <td>no</td>
      <td>["smups", "racing"]</td>
      <td>Specifies the custom profiles to merge</td>
    </tr>
    <tr>
      <td>roms</td>
      <td>string array</td>
      <td>no</td>
      <td>["disk-a.d64", "disk-b.d64"]</td>
      <td>
        Specifies the rom order for multidisk games. If omitted, Load64 enumerates <code>roms/</code> in filesystem order.
      </td>
    </tr>
    <tr>
      <td>vice_args</td>
      <td>string array</td>
      <td>no</td>
      <td>["-autostart-warp", "+confirmonexit", "!maximized"]</td>
      <td>
        Specifies VICE arguments. A token beginning with <code>!</code> removes previously accumulated arguments matching that option name. The option name is defined as the substring following the leading <code>-</code> or <code>+</code> up to <code>=</code> or end of token. VICE arguments are merged with those from other sources with the following priority:
        <ol>
          <li>The game's <code>launch.toml</code> file</li>
          <li>Custom profiles</li>
          <li>The default profile</li>
        </ol>
      </td>
    </tr>
  </tbody>
</table>

## 7.3 library.toml (optional)

Purpose: Defines how the game will be reflected in Load64's game library

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Required</th>
      <th>Example</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>hidden</td>
      <td>boolean</td>
      <td>no</td>
      <td>true</td>
      <td>
        If set to <code>true</code>, the game is excluded from normal library views.
        <br>Defaults to <code>false</code> if omitted.
      </td>
    </tr>
    <tr>
      <td>sort_title</td>
      <td>string</td>
      <td>no</td>
      <td>"Eidolon, The"</td>
      <td>
        Overrides the value used for sorting in the library.
        <br>If omitted, <code>title</code> is used.
        <br>Typically used where leading articles would otherwise distort ordering.
      </td>
    </tr>
  </tbody>
</table>

### 7.4 Media files

Game media files reside in `games/<slug>--<id>/media` and use the following naming convention:

    └── games/
         └── <slug>--<game id>/
           └── media/
                ├── cover-thumbnail.png
                ├── gameplay-screen.png
                ├── loading-screen.png
                └── title-screen.png    

Cover thumbnails

All cover thumbnails must conform to a fixed bounding box of 400 by 600 pixels. This is a hard maximum size. Images must:
  - Preserve original aspect ratio.
  - Not be cropped.
  - Not be stretched.
  - Be fully opaque.
  - Be provided as JPEG or PNG.

At load time, the image is scaled proportionally so that it fits entirely within a 400 by 600 pixel box. Any unused horizontal or vertical space is filled with a solid background colour defined by the application theme. This results in consistent visual height in portrait carousels while preserving original artwork. Images smaller than the bounding box are centred and upscaled.

Screenshots
  
  - Will be displayed inside a fixed bounding box of 360 (h) by 280 (w) pixels.
  - The aspect ratio will preserved.
  - The images will not be cropped.
  - The images must be opaque.
  - Only jpegs and pngs are supported.  
  
Default images will be substituted where necessary 

## 7.5 Roms

Game roms reside in `games/<slug>--<id>/roms`:

    └── games/
         └── <slug>--<game id>/
            └── roms/
                ├── disk1.d64
                └── disk2.d64

There is no enforced naming convention for game roms. See the launch.conf section for how to specify multidisk games

## 7.6 Snapshots

Game snapshots reside in `games/<slug>--<id>/snapshots` and follow the following naming convention:
            
    └── games/
         └── <slug>--<game id>/
            └── snapshots/
                ├── autosave-10s-01.vsf
                ├── autosave-10s-02.vsf
                ├── autosave-10s-03.vsf
                ├── autosave-10s-04.vsf
                ├── autosave-10s-05.vsf
                ├── autosave-10s-06.vsf    
                ├── autosave-5m-01.vsf
                ├── autosave-5m-02.vsf
                ├── quickstart.vsf
                └── custom-save-1.vsf

Snapshots can be specified from the Load64 UI when launching a game. Load64 automatically creates looping autosave snapshots every ten seconds (cycling every minute), and every 5 minutes (cycling every hour). Quickstart snapshots are for launching directly into a games title screen, bypassing trainers and loading screens. Custom saves have no special behaviour. 

## 7.7 Joysticks

Game joystick mappings reside in `games/<slug>--<id>/joysticks`:

    └── games/
         └── <slug>--<game id>/
            └── joysticks/
                └── logitech-f310.toml  

There is no enforced naming convention for game roms. See the Joystick Configuration section for more details.
