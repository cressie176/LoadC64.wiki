## Location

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

## Files

| File                | Required | Height (px) | Width (px) | Notes                                                          |
| ------------------- | -------- | ----------- | ---------- | -------------------------------------------------------------- |
| cover-thumbnail.png | no       | 360         | 270        | Portrait thumbnail used in carousel and library views.         |
| gameplay-screen.png | no       | 800         | 1280       | In-game screenshot displayed in the game details view.         |
| loading-screen.png  | no       | 800         | 1280       | Screenshot of the original C64 loading screen.                 |
| title-screen.png    | no       | 800         | 1280       | Screenshot of the title screen shown in the game details view. |

## Image Scaling

When Load!64 loads images, they are scaled proportionally to fit entirely within the specified bounding box, maintaining the original aspect ratio. Images are letterboxed if necessary and centered both vertically and horizontally. Images smaller than the bounding box are centered and upscaled.

## Supported Formats

Load!64 supports both JPEG and PNG formats.
