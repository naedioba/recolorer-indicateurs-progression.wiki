# Progress circles

The program handles square images: a centered ring on a plain background, whose arc starts at the top and runs clockwise. Other images in the folder are skipped, and the status message says so. The image size and ring thickness are measured automatically.

| Part | What it colors | Creality color |
| --- | --- | --- |
| Arc (percentage) | The part of the circle that grows with the percentage | Blue gradient (`Original`) |
| Rest of the circle | The part of the circle not yet filled | `#101C20` |
| Center text | The percentage written in the middle, if it is drawn on the image | `#FFC64A` |
| Background | Everything else in the image | `#000808` |

- **Original Creality colors**: the original colors of the Ender-3 V3 SE display, with the blue gradient on the arc. Applied to Creality's original images, they leave them strictly unchanged.
- **Green / beige**: green arc `#00FF00` and beige rest of the circle `#E8D6B0`.

Creality's blue gradient cannot be written as a single color code: to keep it, type `Original` in the arc field (the French word `Origine` is also accepted).

On the Ender-3 V3 SE, the progress images are numbers **2527 to 2627** in the `tjc.tft` file (2527 = 0%, 2627 = 100%), all 92 × 92 pixels. Extract them with [TJC TFT Tool](https://github.com/naedioba/TJC_TFT_Tools_Ender-3_V3_SE/releases/tag/v1.0.0_on_publish) and copy these 101 files into a folder.

The program recognizes the parts of the circle by their position, not by their color: you can start again from recolored images and go back to Creality colors. The result is very close to the originals; to get the exact images back, start from the original images.
