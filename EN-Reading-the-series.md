# How the program reads the series

At 0% and close to 100%, the indicator may show a single color, and the number is not always drawn on the image. The program then works out the percentage from the image's place in the series:

- if the file names carry numbers that run over 101 consecutive values, the first number is 0% and the last 100% (for example `0.png` to `100.png`, or `2527_92x92.png` to `2627_92x92.png`);
- otherwise, if the folder holds exactly 101 images, the first one (in numeric order) is 0% and the last one 100%.

If the folder holds only part of the series, the program relies on the colors measured on the other images. The safest choice is still to keep the whole series in the same folder. Images are always listed in numeric order (2, 3… 10), not alphabetical order.
