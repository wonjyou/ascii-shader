# ASCII Shader

A browser tool that turns videos, GIFs, images and your webcam into live ASCII art. The effect runs as a WebGL2 fragment shader, so video plays back in real time.

**[▶ Try it live](https://wonjyou.github.io/ascii-shader/)**

[![The demo pattern rendered as green ASCII characters, with the settings panel on the right](screenshot.png)](https://wonjyou.github.io/ascii-shader/)

Everything lives in a single file, `index.html`. There are no dependencies and no build step.

## Getting started

Open `index.html` in a recent version of Chrome, Edge, Firefox or Safari. An animated demo pattern plays until you load your own media.

To load a file, click **Choose file…** or drag it anywhere onto the page.

| Type | Formats | Notes |
| --- | --- | --- |
| Video | MP4, WebM, MOV | Loops, with play/pause, mute and a seek bar |
| GIF | GIF | Animates with each frame's own timing where the browser supports `ImageDecoder` (Chrome, Edge, recent Safari); other browsers fall back to native GIF playback |
| Image | PNG, JPG, WebP, etc. | |

To use your camera, click **Use webcam** and allow camera access. The preview is mirrored like a selfie view; untick **Mirror webcam** to see it unflipped. **Pause** freezes the current frame, and **Stop webcam** turns the camera off and returns to the demo. Loading a file also turns the camera off.

Files and webcam frames are processed locally in the browser and never uploaded anywhere.

## Controls

The settings panel sits on the right (below the preview on narrow screens). Toggle it with the panel icon in the top-right corner of the preview or by pressing **H**. The page remembers whether the panel was open.

### Style

One click sets the characters, cell size and shading together. Each tile previews its characters, from dark to bright, in the current colors.

| Style | Look |
| --- | --- |
| Classic | The standard `.:-=+*#%@` ramp at a medium cell size |
| Fine | 70 characters in small cells, for the most detail |
| Blocks | Shade blocks `░▒▓█` |
| Halftone | Dots in square cells, like a printed halftone |
| Outline | Strong edge emphasis, so outlines carry the image |
| Matrix | Half-width katakana with extra dither |
| Binary | Just `0` and `1` |
| Bold | Few, heavy characters in large cells |

### Color

Pick a theme: **Green**, **Amber**, **Paper**, **Ice**, **Blue** and **Ember** (a purple-to-gold brightness gradient) draw in fixed colors. **Source** colors each character from the media underneath it, and **Tinted** adds a dim tint of the source behind each character.

Styles and themes combine freely. When you change a setting in Advanced so it no longer matches a style or theme, its heading shows **Custom**.

### Advanced settings

Click **Advanced settings** to open every control. The page remembers whether it was open.

- **Detail**: **Cell size** (3–40px) sets the size of each character cell; smaller cells give more detail. **Char aspect** is each cell's height-to-width ratio.
- **Characters**: choose a character set or type your own, ordered from dark to bright, and set the **Font weight**.
- **Shading**: **Brightness**, **Contrast** and **Gamma** adjust tone before characters are picked. **Dither** adds per-cell noise to break up banding. **Edge emphasis** brightens edges (Sobel filter) so outlines stand out. **Invert** swaps dark and bright.
- **Color**: the color mode (Mono, Source color, Source color + tinted background, or Luma gradient), the foreground and background colors, and **Saturation** for the source-color modes.

**Reset all settings** returns to Classic and Green.

### Export

- **Output resolution**: the size of the rendered canvas, which also sets the size of exports.
- **Save PNG**: downloads the current frame.
- **Record / Stop**: records the canvas to a video file. It's WebM in most browsers and MP4 in Safari.

## How it works

1. The current video, GIF, image or webcam frame is uploaded to a texture each frame, and mipmaps are generated.
2. For each character cell, the shader samples the source at the cell's center from the mip level that matches the cell size, which gives the cell's average color.
3. The cell's brightness goes through the brightness, contrast, gamma, invert, dither and edge adjustments, then picks a character from the ramp.
4. The characters are pre-rendered into a glyph atlas texture, and the shader draws the chosen glyph into the cell in the selected colors.

## Requirements

- A browser with WebGL2.
- Frame-accurate GIF playback needs the `ImageDecoder` API.
- Recording needs `MediaRecorder`.
- The webcam needs `getUserMedia`, which browsers only allow on secure pages: the live site (https) or `localhost`. If the camera won't start when `index.html` is opened straight from disk, serve the folder locally (for example `npx serve`) and open it on `localhost`.
