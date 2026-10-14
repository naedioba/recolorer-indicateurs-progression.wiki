# Putting the images back into the display

For the Ender-3 V3 SE display, use **TJC TFT Tool** (available here: [TJC TFT Tool](https://github.com/naedioba/TJC_TFT_Tools_Ender-3_V3_SE/releases/tag/v1.0.0_on_publish)):

1. With TJC TFT Tool, rebuild the `tjc.tft` file, using the program's output folder as the image folder.
2. Check the resulting file with TJC TFT Tool.
3. Install it on the printer following the display update procedure.

Solid colors usually compress better than gradients. Still, keep an eye on the remaining margin reported by TJC TFT Tool.

## Creating images from scratch

To draw a new series of circles or bars instead of recoloring an existing one, use the [Progress Indicator Generator](https://github.com/naedioba/generateur-indicateurs-progression).
