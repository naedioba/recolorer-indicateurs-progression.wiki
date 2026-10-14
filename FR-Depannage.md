# Dépannage

| Message ou symptôme | Cause | Solution |
| --- | --- | --- |
| « Windows a protégé votre ordinateur » | Programme non signé numériquement | Informations complémentaires, puis Exécuter quand même |
| L'antivirus bloque ou supprime le .exe | Faux positif courant pour les programmes empaquetés avec PyInstaller | Autorisez le fichier dans l'antivirus, ou utilisez la version Python |
| Le .exe met quelques secondes à s'ouvrir | Il se décompresse en mémoire au démarrage | Comportement normal |
| « Aucune image de cercle (de barre) dans ce dossier » | Mauvais type choisi, ou mauvais dossier | Vérifiez le dossier, ou cliquez sur ◀ Changer de type |
| « N image(s) ignorée(s) » | Le dossier contient des images d'une autre forme | Sans conséquence ; pour plus de clarté, gardez seulement la série dans le dossier |
| Les images proches de 0 % ou de 100 % prennent la mauvaise couleur | Série incomplète dans le dossier | Placez toute la série (0 à 100 %) dans le même dossier, en partant des images d'origine |
| « Couleurs d'origine » affiche un message | Aucun dossier d'entrée n'est encore choisi | Choisissez d'abord le dossier des images |
| « Couleur invalide » | Le code saisi n'est pas au format `#RRVVBB` | Corrigez le code, par exemple `#00FF00`, ou utilisez Choisir… |
| « ModuleNotFoundError » | Bibliothèques ou fichiers moteurs absents (version Python) | Lancez `python -m pip install pillow numpy` et gardez les fichiers `moteur_*.py` à côté du programme |
| Le bouton Aide signale un manuel introuvable | Dossier `aide` absent (version Python) | Replacez le dossier `aide` à côté de `recolorer_progression.py` |
