# Ligne de commande

Avec la version Python, la recoloration avec les couleurs Vert / beige est aussi possible sans fenêtre. La version .exe s'utilise uniquement avec son interface.

| Commande | Effet |
| --- | --- |
| `python recolorer_progression.py` | Ouvre l'interface graphique |
| `python recolorer_progression.py cercles dossier` | Recolore les cercles dans `dossier_recolore` |
| `python recolorer_progression.py barres dossier sortie` | Recolore les barres dans le dossier `sortie` |
| `python recolorer_progression.py dossier` | Devine le type : images carrées → cercles, images en largeur → barres |

Les mots anglais `circles` et `bars` sont aussi acceptés. Ajoutez `--lang fr` ou `--lang en` pour choisir la langue des messages. Si un chemin contient des espaces, mettez-le entre guillemets.
