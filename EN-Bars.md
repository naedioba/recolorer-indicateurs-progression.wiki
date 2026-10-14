# Progress bars

The program handles images at least twice as wide as they are tall: a horizontal bar in solid colors, with square or rounded corners (up to a "pill" shape), with or without a border, whose fill starts on the left and ends with a vertical edge. Other images in the folder are skipped.

| Part | What it colors |
| --- | --- |
| Fill (percentage) | The part of the bar that grows with the percentage |
| Rest of the bar | The part of the bar not yet filled |
| Border | The outline around the bar (no effect if the bar has no border) |
| Background | The outside of the bar, mostly visible in rounded corners |

- **Original colors**: the colors measured on the images of the input folder. Applied to those same images, they leave them strictly unchanged. This button first asks you to choose the folder.
- **Green / beige**: green fill `#00FF00`, beige rest `#E8D6B0`, white border and black background.

The bar shape (margins, border thickness, corner rounding) is measured once on the most filled image of the series; the color of the rest of the bar, on the least filled one. If the folder holds images of several sizes, each size is analyzed separately.

Not supported: vertical bars, fills with a rounded end, strong gradients and text drawn inside the bar.
