# Command line

With the Python version, recoloring with the Green / beige colors also works without a window. The .exe version is used through its interface only.

| Command | Effect |
| --- | --- |
| `python recolorer_progression.py` | Opens the graphical interface |
| `python recolorer_progression.py circles folder` | Recolors the circles into `folder_recolored` |
| `python recolorer_progression.py bars folder output` | Recolors the bars into the `output` folder |
| `python recolorer_progression.py folder` | Guesses the type: square images → circles, landscape images → bars |

The French words `cercles` and `barres` are also accepted. Add `--lang en` or `--lang fr` to choose the message language. If a path contains spaces, put it in quotes.
