## 1. Overview

```
games/
└── <game-slug>--<id>/
    └──media/
       ├── cover-thumbnail.png
       ├── gameplay-screen.png
       ├── loading-screen.png
       └── title-screen.png
```

**Directory**: `<data-dir>/games/<game-slug>--<id>/media/`<br/>
**Required**: No<br/>

## 2. Files

| File                | Required | Height (px) | Width (px) | Notes                                                          |
| ------------------- | -------- | ----------- | ---------- | -------------------------------------------------------------- |
| cover-thumbnail.png | no       | 360         | 270        | Portrait thumbnail used in carousel and library views.         |
| gameplay-screen.png | no       | 800         | 1280       | In-game screenshot displayed in the game details view.         |
| loading-screen.png  | no       | 800         | 1280       | Screenshot of the original C64 loading screen.                 |
| title-screen.png    | no       | 800         | 1280       | Screenshot of the title screen shown in the game details view. |

## 3. Image Scaling

When Load!64 loads images, they are scaled proportionally to fit entirely within the specified bounding box, maintaining the original aspect ratio. Images are letterboxed if necessary and centered both vertically and horizontally. Images smaller than the bounding box are centered and upscaled.

## 4. Supported Formats

Load!64 supports both JPEG and PNG formats.
