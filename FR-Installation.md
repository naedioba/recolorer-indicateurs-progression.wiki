# Installation

Téléchargez la dernière version sur la page des [Releases](https://github.com/naedioba/recolorer-indicateurs-progression/releases).

Deux versions existent : un programme Windows prêt à l'emploi (.exe), et une version Python pour les autres systèmes ou pour modifier le code.

### Version Windows (.exe) — recommandée

Aucune installation : décompressez l'archive et double-cliquez sur `Recolorer progression.exe`. Python n'est pas nécessaire et le manuel est intégré au programme. L'archive contient aussi le fichier `LICENSE`.

Au premier lancement, Windows SmartScreen peut afficher « Windows a protégé votre ordinateur », car le programme n'est pas signé numériquement. Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

### Version Python

1. Téléchargez Python 3 depuis python.org et lancez l'installeur. Cochez impérativement la case **Add python.exe to PATH** avant de cliquer sur Install.
2. Ouvrez l'invite de commandes (touche Windows, tapez `cmd`) et vérifiez l'installation avec `python --version`.
3. Installez les bibliothèques nécessaires avec `python -m pip install pillow numpy`.
4. Placez tous les fichiers du logiciel dans un même dossier.

| Fichier | Rôle |
| --- | --- |
| `recolorer_progression.py` | Le programme à lancer : interface graphique et ligne de commande |
| `moteur_cercles.py` | Le traitement des cercles |
| `moteur_barres.py` | Le traitement des barres |
| `aide\` | Le manuel, en français et en anglais |
| `icone.ico` | Icône de la fenêtre (facultative) |
| `LICENSE` | Le texte de la licence GNU GPL version 3 |

Pour lancer l'interface, double-cliquez sur `recolorer_progression.py`, ou tapez `python recolorer_progression.py` dans l'invite de commandes, depuis le dossier du logiciel. Sous Windows, tapez `python` et non `python3`.
