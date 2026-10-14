# Barres de progression

Le logiciel traite les images au moins deux fois plus larges que hautes : une barre horizontale en aplats de couleur, aux coins droits ou arrondis (jusqu'à la forme « pilule »), avec ou sans contour, dont le remplissage part de la gauche et se termine par un bord vertical. Les autres images du dossier sont ignorées.

| Partie | Ce qu'elle colore |
| --- | --- |
| Remplissage (pourcentage) | La partie de la barre qui avance avec le pourcentage |
| Reste de la barre | La partie de la barre pas encore remplie |
| Contour | La bordure autour de la barre (sans effet si la barre n'a pas de contour) |
| Fond | L'extérieur de la barre, visible surtout dans les coins arrondis |

- **Couleurs d'origine** : les couleurs mesurées sur les images du dossier d'entrée. Appliquées à ces mêmes images, elles les laissent strictement identiques. Ce bouton demande d'abord de choisir le dossier.
- **Vert / beige** : remplissage vert `#00FF00`, reste beige `#E8D6B0`, contour blanc et fond noir.

La forme de la barre (marges, épaisseur du contour, arrondi des coins) est mesurée une fois sur l'image la plus remplie de la série ; la couleur du reste de la barre, sur la moins remplie. Si le dossier contient des images de plusieurs tailles, chaque taille est analysée séparément.

Ne sont pas pris en charge : les barres verticales, les remplissages à bout arrondi, les dégradés marqués et le texte dessiné dans la barre.
