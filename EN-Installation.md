# Installation

Download the latest version from the [Releases](https://github.com/naedioba/recolorer-indicateurs-progression/releases) page.

Two versions exist: a ready-to-use Windows program (.exe), and a Python version for other systems or for changing the code.

### Windows version (.exe) — recommended

No installation: unzip the archive and double-click `Recolorer progression.exe`. Python is not required and the manual is built into the program. The archive also contains the `LICENSE` file.

On first launch, Windows SmartScreen may show "Windows protected your PC", because the program is not digitally signed. Click **More info**, then **Run anyway**.

### Python version

1. Download Python 3 from python.org and run the installer. Be sure to tick **Add python.exe to PATH** before clicking Install.
2. Open the command prompt (Windows key, type `cmd`) and check the installation with `python --version`.
3. Install the required libraries with `python -m pip install pillow numpy`.
4. Put all the program files in one folder.

| File | Purpose |
| --- | --- |
| `recolorer_progression.py` | The program to run: graphical interface and command line |
| `moteur_cercles.py` | Circle processing |
| `moteur_barres.py` | Bar processing |
| `aide\` | The manual, in French and English |
| `icone.ico` | Window icon (optional) |
| `LICENSE` | The text of the GNU General Public License version 3 |

To open the interface, double-click `recolorer_progression.py`, or type `python recolorer_progression.py` in the command prompt from the program folder. On Windows, type `python`, not `python3`.
