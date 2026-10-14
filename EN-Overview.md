# Overview

## Overview

Progress Indicator Recolorer changes the colors of a series of progress images, from 0 to 100%, while keeping exactly the same size. It handles two types of images:

| Type | Parts recolored | Example |
| --- | --- | --- |
| Progress circles | Arc (percentage), rest of the circle, center text, background | The 101 progress images of the Ender-3 V3 SE display |
| Progress bars | Fill (percentage), rest of the bar, border, background | A horizontal bar with square or rounded corners |

In both cases, the program measures the shape of the indicator on the images themselves (thickness, rounding, where the arc or fill ends), then redraws it with the new colors while keeping the edges smooth.

The work takes four steps:

1. Choose the image type when the program opens.
2. Choose the image folder and the new colors, with a live preview.
3. Recolor all the images at once.
4. Put the images back into the display, for example with **TJC TFT Tool** for a `tjc.tft` file (available here: [TJC TFT Tool](https://github.com/naedioba/TJC_TFT_Tools_Ender-3_V3_SE/releases/tag/v1.0.0_on_publish)).

What the program does not do: it does not change the shape of the indicator, the displayed percentage or the font. It only changes colors.

The interface is available in English and French.

## Before you start

Always keep an untouched copy of the original images and, where relevant, of the original `tjc.tft` file: it is your safest way back.

- Put the whole series, from 0 to 100%, in a folder that contains only these images.
- Save the recolored images in a **different folder** from the originals.
- This software is not affiliated with Creality or TJC. It is provided without any warranty: you use it at your own risk.

## Examples

Ender-3 V3 SE circles: original images (first row), then recolored in Green / beige and in a custom style:

![Circles before / after](images/exemples_cercles.png)

Bars: original images, then recolored in Green / beige and in a custom style:

![Bars before / after](images/exemples_barres.png)
