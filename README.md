# Logo safe areas for motion designers

![Cinema, vertical video and square avatar guides](./previews/preview-overview-grid.png)

Drop a transparent PNG above your edit or import an SVG to adjust the guides. For one vertical master across three feeds, start with [Universal PNG](./templates/png/9x16-universal-social-1080x1920.png). Center the visible mark at **(495, 865)** to balance the available space. The white crosshair marks the physical frame center at (540, 960).

**Gold** bounds the logo. **Cyan** marks secondary guides and interface space. **Amber** reserves room for captions or cards. Keep the entire animation inside the usable area, including overshoot, extrusion and any glow needed for legibility.

## Pick a frame

Coordinates are pixel edges measured from the upper left, with x increasing right and y increasing down. The last column gives the gold box as left, top to right, bottom. Subtract the endpoints to get the size.

| Guide | Canvas | Gold box size | Bounds in px |
|---|---:|---:|---|
| YouTube Cinema [SVG](./templates/svg/16x9-youtube-cinema-1920x1080.svg) · [PNG](./templates/png/16x9-youtube-cinema-1920x1080.png) | 1920×1080 | 1152×648 | (384, 216) to (1536, 864) |
| Square [SVG](./templates/svg/1x1-square-social-1080x1080.svg) · [PNG](./templates/png/1x1-square-social-1080x1080.png) | 1080×1080 | 691.2×691.2 | (194.4, 194.4) to (885.6, 885.6) |
| Universal [SVG](./templates/svg/9x16-universal-social-1080x1920.svg) · [PNG](./templates/png/9x16-universal-social-1080x1920.png) | 1080×1920 | 870×1230 | (60, 250) to (930, 1480) |
| TikTok [SVG](./templates/svg/9x16-tiktok-1080x1920.svg) · [PNG](./templates/png/9x16-tiktok-1080x1920.png) | 1080×1920 | 882×1280 | (48, 200) to (930, 1480) |
| Instagram Reels [SVG](./templates/svg/9x16-instagram-reels-1080x1920.svg) · [PNG](./templates/png/9x16-instagram-reels-1080x1920.png) | 1080×1920 | 888×1250 | (60, 250) to (948, 1500) |
| YouTube Shorts [SVG](./templates/svg/9x16-youtube-shorts-1080x1920.svg) · [PNG](./templates/png/9x16-youtube-shorts-1080x1920.png) | 1080×1920 | 888×1340 | (48, 180) to (936, 1520) |

![Four vertical guides compared](./previews/preview-9x16-comparison.png)

The measurements are exact for these templates. The UI reserves are design estimates. Device layouts, expanded captions and placement choices vary. Check your final frame in the target app.

- **Universal** intersects the three vertical boxes, leaving 250 px above, 440 below, 60 left and 150 right. TikTok reserves space for tabs, actions, captions, sound and navigation. Shorts allows for top icons, engagement controls and the channel, title and subscribe area.
- **Reels** includes a centered 4:5 profile-grid crop test spanning y = 285–1635. A stacked wordmark beginning at y = 250 loses its first 35 px in that crop. Keep essential details within y = 285–1500 for both views. Test the actual cover framing separately.

![Cinema and circular avatar guides](./previews/preview-16x9-and-1x1.png)

- **Cinema** uses 90% action safe (1728×972 at 96, 54), 80% title safe (1536×864 at 192, 108) and a 60% optical box. Four small crosses mark thirds. During the end screen, exclude both amber 480×270 examples at (96, 756) and (1344, 756) even where they overlap gold. Adjust for your actual cards.
- **Square** uses an 88% feed box inset 64.8 px and a 64% optical box. The avatar circles share center (540, 540) and measure 1080 and 885.6 px across. Check corners against the inner 82% circle, especially on broad monograms.

## Use in your editor

1. **Figma** — Create a frame matching the canvas. Drag in the SVG, align it to the top left at original size and lock it above your design. Hide the guide before exporting the frame.
2. **Premiere Pro** — Import the PNG. Place it on a track above the sequence, extend it across the reveal and check Motion scale at 100% with centered position. Disable track output before export.
3. **DaVinci Resolve** — Match timeline resolution, import the PNG into the Media Pool and place it on V2 above the edit. Check Zoom 1.0 and centered framing. Disable the guide track before delivery.
4. **CapCut** — Set the canvas ratio, add the PNG as an overlay and align all four edges without cropping. Extend its duration, inspect the animation and remove the overlay before export.
5. **After Effects** — Import the PNG as footage, place it at the top of a matching composition and choose Layer > Guide Layer. Lock it and confirm the render excludes guides.

Use square pixels. For a centered 1080×1922 source, trim one row from each end vertically to reach 1080×1920 before alignment. Stretching the overlay changes its coordinates. Ignore invisible padding in the logo file when judging balance. Leave breathing room around the visible letters and check the widest frame at phone size.

## License and credits

[MIT](./LICENSE). Contributions are welcome via the [guide](./CONTRIBUTING.md).

Made by [YayFX](https://yayfx.com/), featuring a free browser [3D GIF maker](https://yayfx.com/3d-gif-maker/) and AI logo animations with custom sound at up to 1080p in native 16:9, 9:16 and 1:1 formats (from $4.99 for 2 films, no subscription).
