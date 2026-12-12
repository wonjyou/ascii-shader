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

### Detail

- **Cell size** (3–40px): the size of each character cell. Smaller cells give more detail.
- **Char aspect**: the height-to-width ratio of each cell.
- **Output resolution**: the size of the rendered canvas, which also sets the size of exports.

### Characters

- **Presets**: Standard, Detailed (70 characters), Blocks, Dots, Binary, Minimal, Matrix.
- **Custom**: type your own characters, ordered from dark to bright.
- **Font weight**: how heavy the characters are drawn.

### Shading

- **Brightness**, **Contrast**, **Gamma**: tone adjustments applied before characters are picked.
- **Dither**: adds per-cell noise to break up visible banding between shades.
- **Edge emphasis**: brightens edges (Sobel filter) so outlines stand out.
- **Invert**: swaps dark and bright.

### Color

- **Mono**: characters in the foreground color on the background color.
- **Source color**: each character takes the color of the media underneath it.
- **Source color + tinted background**: as above, with a dimmed tint of the source behind each character.
- **Luma gradient**: blends from the background color to the foreground color by brightness.
- **Saturation**: boosts or mutes color in the source-color modes.

**Reset settings** restores every control to its default.

### Export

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
