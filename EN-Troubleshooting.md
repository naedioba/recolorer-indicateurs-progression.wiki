# Troubleshooting

| Message or symptom | Cause | Solution |
| --- | --- | --- |
| "Windows protected your PC" | The program is not digitally signed | More info, then Run anyway |
| The antivirus blocks or deletes the .exe | Common false positive for programs packaged with PyInstaller | Allow the file in your antivirus, or use the Python version |
| The .exe takes a few seconds to open | It unpacks itself into memory at startup | Normal behavior |
| "No circle (bar) images in this folder" | Wrong type chosen, or wrong folder | Check the folder, or click ◀ Change type |
| "N image(s) skipped" | The folder contains images of another shape | Harmless; for clarity, keep only the series in the folder |
| Images close to 0% or 100% get the wrong color | Incomplete series in the folder | Put the whole series (0 to 100%) in the same folder, starting from the original images |
| "Original colors" shows a message | No input folder has been chosen yet | Choose the image folder first |
| "Invalid color" | The code entered is not in `#RRGGBB` format | Fix the code, for example `#00FF00`, or use Choose… |
| "ModuleNotFoundError" | Libraries or engine files missing (Python version) | Run `python -m pip install pillow numpy` and keep the `moteur_*.py` files next to the program |
| The Help button reports a missing manual | The `aide` folder is missing (Python version) | Put the `aide` folder back next to `recolorer_progression.py` |
