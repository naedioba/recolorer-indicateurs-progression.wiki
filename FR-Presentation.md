# Présentation

## Présentation

Recolorer les indicateurs de progression change les couleurs d'une série d'images de progression, de 0 à 100 %, en gardant exactement leur taille. Il traite deux types d'images :

| Type | Parties recolorées | Exemple |
| --- | --- | --- |
| Cercles de progression | Arc (pourcentage), reste du cercle, texte au milieu, fond | Les 101 images de progression de l'écran de l'Ender-3 V3 SE |
| Barres de progression | Remplissage (pourcentage), reste de la barre, contour, fond | Une barre horizontale, aux coins droits ou arrondis |

Dans les deux cas, le logiciel mesure la forme de l'indicateur sur les images elles-mêmes (épaisseur, arrondis, fin de l'arc ou du remplissage), puis le redessine avec les nouvelles couleurs en gardant les bords adoucis.

Le travail se fait en quatre étapes :

1. Choisir le type d'images à l'ouverture du logiciel.
2. Choisir le dossier des images et les nouvelles couleurs, avec un aperçu en direct.
3. Recolorer toutes les images en une fois.
4. Remettre les images dans l'écran, par exemple avec **TJC TFT Tool** pour un fichier `tjc.tft` (à télécharger ici : [TJC TFT Tool](https://github.com/naedioba/TJC_TFT_Tools_Ender-3_V3_SE/releases/tag/v1.0.0_on_publish)).

Ce que le logiciel ne fait pas : il ne modifie ni la forme de l'indicateur, ni le pourcentage affiché, ni la police. Il ne change que les couleurs.

L'interface est disponible en français et en anglais.

## Avant de commencer

Conservez toujours une copie intacte des images d'origine et, le cas échéant, du fichier `tjc.tft` d'origine : c'est votre moyen le plus sûr de revenir en arrière.

- Placez toute la série, de 0 à 100 %, dans un dossier qui ne contient que ces images.
- Enregistrez les images recolorées dans un **autre dossier** que celui des originaux.
- Ce logiciel n'est affilié ni à Creality, ni à TJC. Il est fourni sans aucune garantie : vous l'utilisez sous votre responsabilité.

## Exemples

Cercles de l'Ender-3 V3 SE : images d'origine (1re ligne), puis recolorées en Vert / beige et dans un style personnalisé :

![Cercles avant / après](images/exemples_cercles.png)

Barres : images d'origine, puis recolorées en Vert / beige et dans un style personnalisé :

![Barres avant / après](images/exemples_barres.png)
