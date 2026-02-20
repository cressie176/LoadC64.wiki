# Load64 Configuration

## 1. Data Directory Structure

The Load64 data directory contains the following structure:

    Load64/
    ├── load64.toml
    ├── cache/
    │   ├── library.data
    │   └── index.toml
    ├── games/
    ├── profiles/
    └── state/
        └── state.toml        

## 2. Initialisation Behaviour

On application startup:

1. If the data directory structure does not exist:
 - Create it.
 - Run the full first run initiation routine.
 - Persist captured configuration to load64.toml.
2. If the data directory structure needs repairing:
  - Recreate any directories
  - Rerun the initiation routine
  - Use the existing configuration where possible.
  - Persist captured configuration to load64.tml
3. Index the key files in games/<game> (i.e. game.toml, library.toml, media/**, roms/**)
  - If the index is stale or missing, perform a full audit and persist library.data
  - Initialise the game library from library.data

## 3. Load64 Configuration

Directory: `/`
File: `load64.toml`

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
      <td>vice_path</td>
      <td>string (filesystem path)</td>
      <td>yes</td>
      <td>
        <pre><code>vice_path = "/Applications/VICE"</code></pre>
      </td>
      <td>
        Absolute path to the VICE installation directory. Must NOT reference a valid VICE binary. Validated during initialisation.
      </td>
    </tr>
    <tr>
      <td>log_level</td>
      <td>string</td>
      <td>no</td>
      <td>debug<td/>
      <td>One of: <code>trace</code>, <code>debug</code>, <code>info</code>, <code>warn</code>, <code>error</code></td>
    </tr>
    <tr>
      <td>log_file</td>
      <td>string (filesystem path)</td>
      <td>no</td>
      <td>debug.log<td/>
      <td>An absolute or relative file path for capturing log output</td>
    </tr>    
  </tbody>
</table>

## 3 Cache

Load64 caches the Game Library data for faster start-up. The cache validation check uses the relative path, size and mtime for the following files:

- load64.toml
- games/*/game.toml
- games/*/library.toml
- games/*/roms/\*
- games/*/media/\*

## 4. State

Directory: `state/`
File: `state.toml`

Contains application state, including

  - Last launched game id
  - Last window size

## 5. Profiles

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

## 6. Games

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

### 6.1. game.toml (required)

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
      <td>string</td>
      <td>yes</td>
      <td>
        <pre><code>id = "12345"</code></pre>
      </td>
      <td>GameBase ID for the game. Must be unique within the library.</td>
    </tr>
    <tr>
      <td>title</td>
      <td>string</td>
      <td>yes</td>
      <td>
        <pre><code>title = "Wizball"</code></pre>
      </td>
      <td>Display title shown in the UI.</td>
    </tr>
    <tr>
      <td>publisher</td>
      <td>string</td>
      <td>no</td>
      <td>
        <pre><code>publisher = "Ocean Software"</code></pre>
      </td>
      <td>Name of the publishing company.</td>
    </tr>
    <tr>
      <td>year</td>
      <td>integer</td>
      <td>no</td>
      <td>
        <pre><code>year = 1987</code></pre>
      </td>
      <td>Original release year.</td>
    </tr>
    <tr>
      <td>genre</td>
      <td>string</td>
      <td>no</td>
      <td>
        <pre><code>genre = "Shooter"</code></pre>
      </td>
      <td>Primary genre classification.</td>
    </tr>
    <tr>
      <td>notes</td>
      <td>string</td>
      <td>no</td>
      <td>
        <pre><code>notes = "Side-scrolling shooter designed by Sensible Software."</code></pre>
      </td>
      <td>Free-form descriptive notes displayed in the game details view.</td>
    </tr>
  </tbody>
</table>

### 6.2 launch.toml (optional)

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
      <td>
        <pre><code>profiles = [
  "smups.toml",
  "racing.toml"
]</code></pre>
      </td>
      <td>Specifies the custom profiles to merge</td>
    </tr>
    <tr>
      <td>roms</td>
      <td>string array</td>
      <td>no</td>
      <td>
        <pre><code>roms = [
  "disk-a.d64",
  "disk-b.d64"
]</code></pre>
      </td>
      <td>
        Specifies the rom order for multidisk games. If omitted, Load64 enumerates <code>roms/</code> in filesystem order.
      </td>
    </tr>
    <tr>
      <td>vice_args</td>
      <td>string array</td>
      <td>no</td>
      <td>
        <pre><code>vice_args = [
  "-autostart-warp",
  "+confirmonexit",
  "!maximized"
]</code></pre>
      </td>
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

## 6.3 library.toml (optional)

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
      <td>
        <pre><code>hidden = true</code></pre>
      </td>
      <td>
        If set to <code>true</code>, the game is excluded from normal library views.
        <br>Defaults to <code>false</code> if omitted.
      </td>
    </tr>
    <tr>
      <td>sort_title</td>
      <td>string</td>
      <td>no</td>
      <td>
        <pre><code>title = "Eidolon, The"
sort_title = "Eidolon, The"</code></pre>
      </td>
      <td>
        Overrides the value used for sorting in the library.
        <br>If omitted, <code>title</code> is used.
        <br>Typically used where leading articles would otherwise distort ordering.
      </td>
    </tr>
  </tbody>
</table>

### 6.4 Media files

Game media files reside in `games/<slug>--<id>/media` and use the following naming convension:

    └── games/
         └── <slug>--<game id>/
           └── media/
                ├── cover-thumbnail.png
                ├── gameplay-screen.png
                ├── loading-screen.png
                └── title-screen.png    

Cover thumbnails

  - Will be displayed inside a fixed bounding box of 360 (h) by 280 (w) pixels.
  - The aspect ratio will preserved.
  - The images will not be cropped.
  - The images must be opaque.
  - Only jpegs and pngs are supported.

  Screenshots
  
  - Will be displayed inside a fixed bounding box of 360 (h) by 280 (w) pixels.
  - The aspect ratio will preserved.
  - The images will not be cropped.
  - The images must be opaque.
  - Only jpegs and pngs are supported.  
  
Default images will be substituted where necessary 

## Roms

Game roms reside in `games/<slug>--<id>/roms`:

    └── games/
         └── <slug>--<game id>/
            └── roms/
                ├── disk1.d64
                └── disk2.d64

There is no enforced naming convension for game roms. See the launch.conf section for how to specify multidisk games

## Snapshots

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

## Joysticks

Game joystick mappings reside in `games/<slug>--<id>/joysticks`:

    └── games/
         └── <slug>--<game id>/
            └── joysticks/
                └── logitech-f310.toml  

There is no enforced naming convension for game roms. See the Joystick Configuration section for more details.
