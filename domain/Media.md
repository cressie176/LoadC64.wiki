## 1. Overview

```
┌───────────────────────────────┐            ┌────────────────────────────────────────────┐
│                               │           ╱│                                            │
│             Game              │┼─────────○─│                   Media                    │
│                               │           ╲│                                            │
└───────────────────────────────┘            ├────────────────────────────────────────────┤
                                             │ id: integer [pk]                           │
                                             │ game_id: integer [fk, required]            │
                                             │ slot: media_slots [unique(Game), required] │
                                             │ filename: text [required]                  │
                                             └────────────────────────────────────────────┘
```

Media files for a game are stored in the game's media directory, organised into subfolders by type. Filenames are user-defined. The assignment of a file to a media slot (e.g. loading screen, gameplay screen) is recorded in the Media table.

Cover images are stored under `media/cover/` and screenshot images under `media/screenshots/`. LoadC64 scans these subfolders when the relevant selection screen is displayed to build the list of candidate images. Candidates are ordered by file creation timestamp, oldest first.

```
games/
└── <game-slug>--<id>/
    └── media/
        ├── cover/
        │   ├── <user-defined>.png
        │   └── ...
        └── screenshots/
            ├── <user-defined>.png
            └── ...
```

For example, a game with slug `knight-lore` and id `42` might have:

```
games/
└── knight-lore--42/
    └── media/
        ├── cover/
        │   └── knight-lore-cover.jpg
        └── screenshots/
            ├── knight-lore-loading.png
            ├── knight-lore-title.png
            └── knight-lore-gameplay.png
```

With corresponding Media records:

| id | game_id | slot            | filename                    |
|----|---------|-----------------|-----------------------------|
| 1  | 42      | loading_screen  | knight-lore-loading.png     |
| 2  | 42      | title_screen    | knight-lore-title.png       |
| 3  | 42      | gameplay_screen | knight-lore-gameplay.png    |
| 4  | 42      | cover_thumbnail | knight-lore-cover.jpg       |

## 2. Media Table

| Field    | Type        | Constraints               | Description                                          |
|----------|-------------|---------------------------|------------------------------------------------------|
| id       | integer     | pk                        | Surrogate primary key.                               |
| game_id  | integer     | fk, required              | Foreign key to Game.                                 |
| slot     | media_slots | unique(game_id), required | The media slot this file is assigned to.             |
| filename | text        | required                  | Filename of the image in the game's media directory. |

At most one file may be assigned to each slot per game.

## 3. Slots

| Slot             | Required | Height (px) | Width (px) | Notes                                                          |
|------------------|----------|-------------|------------|----------------------------------------------------------------|
| cover_thumbnail  | no       | 360         | 270        | Portrait thumbnail used in carousel and library views.         |
| loading_screen   | no       | 800         | 1280       | Screenshot of the original C64 loading screen.                 |
| title_screen     | no       | 800         | 1280       | Screenshot of the title screen shown in the game details view. |
| gameplay_screen  | no       | 800         | 1280       | In-game screenshot displayed in the game details view.         |

## 4. Image Scaling

When LoadC64 loads images, they are scaled proportionally to fit entirely within the specified bounding box, maintaining the original aspect ratio. Images are letterboxed if necessary and centered both vertically and horizontally. Images smaller than the bounding box are centered and upscaled.

## 5. Supported Formats

LoadC64 supports both JPEG and PNG formats.
