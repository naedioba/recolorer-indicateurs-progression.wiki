# Comment le logiciel lit la série

À 0 % et près de 100 %, l'indicateur peut n'avoir qu'une seule couleur, et le chiffre n'est pas toujours dessiné sur l'image. Le logiciel déduit alors le pourcentage de la place de l'image dans la série :

- si les noms des fichiers portent des numéros qui se suivent sur 101 valeurs, le premier numéro vaut 0 % et le dernier 100 % (par exemple `0.png` à `100.png`, ou `2527_92x92.png` à `2627_92x92.png`) ;
- sinon, si le dossier contient exactement 101 images, la première (dans l'ordre des numéros) vaut 0 % et la dernière 100 %.

Si le dossier ne contient qu'une partie de la série, le logiciel s'appuie sur les couleurs mesurées sur les autres images. Le plus sûr reste de placer toute la série dans le même dossier. Les images sont toujours listées dans l'ordre des numéros (2, 3… 10), et non dans l'ordre alphabétique.
