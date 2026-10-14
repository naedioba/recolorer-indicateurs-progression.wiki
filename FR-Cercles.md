# Cercles de progression

Le logiciel traite les images carrées : un anneau centré sur fond uni, dont l'arc part du haut et tourne dans le sens des aiguilles d'une montre. Les autres images du dossier sont ignorées, et le message d'état l'indique. La taille de l'image et l'épaisseur de l'anneau sont mesurées automatiquement.

| Partie | Ce qu'elle colore | Couleur Creality |
| --- | --- | --- |
| Arc (pourcentage) | La partie du cercle qui avance avec le pourcentage | Dégradé bleu (`Origine`) |
| Reste du cercle | La partie du cercle pas encore remplie | `#101C20` |
| Texte au milieu | Le pourcentage écrit au centre, s'il est dessiné sur l'image | `#FFC64A` |
| Fond | Tout le reste de l'image | `#000808` |

- **Couleurs originales Creality** : les couleurs d'origine de l'écran de l'Ender-3 V3 SE, avec le dégradé bleu de l'arc. Appliquées aux images d'origine de Creality, elles les laissent strictement identiques.
- **Vert / beige** : arc vert `#00FF00` et reste du cercle beige `#E8D6B0`.

Le dégradé bleu de Creality ne peut pas s'écrire avec un seul code couleur : pour le garder, tapez `Origine` dans le champ de l'arc (le mot anglais `Original` est aussi accepté).

Sur l'Ender-3 V3 SE, les images de progression sont les numéros **2527 à 2627** du fichier `tjc.tft` (2527 = 0 %, 2627 = 100 %), toutes en 92 × 92 pixels. Extrayez-les avec [TJC TFT Tool](https://github.com/naedioba/TJC_TFT_Tools_Ender-3_V3_SE/releases/tag/v1.0.0_on_publish) et copiez ces 101 fichiers dans un dossier.

Le logiciel reconnaît les parties du cercle par leur position, et non par leur couleur : vous pouvez repartir d'images déjà recolorées et revenir aux couleurs Creality. Le résultat est très proche des originaux ; pour retrouver les images exactes, repartez des images d'origine.
