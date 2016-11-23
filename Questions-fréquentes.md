# Questions fréquentes

## Comment signaler un comportement anormal ?

Si vous obtenez un message d'erreur ou bien vous constatez un comportement anormal, voici la procédure à suivre :

  - vérifier dans cette documentation si par hasard rien ne correspond à une explication du comportement constaté ;)
  - regarder l'onglet dédié à isogeo dans la fenêtre des messages de QGIS :

  [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/qgis_log_view_tab_isogeo.png|alt=Screenshot: QGIS message log - Isogeo tab]]

  - ouvrir l'onglet paramètres et cliquer sur le bouton "Signaler un problème sur le bug tracker" :

  [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/settings_resources_fr.png.png|alt=Screenshot: settings - report]]

  Joindre une capture de l'onglet de la fenêtre messages et *surtout le fichier log_isogeo_plugin.log* situé dans le dossier d'installation du plugin (`C:\Users\%USERNAME%\.qgis2\python\plugins` pour Windows ou `/home/$USER/.qgis2/python/plugins` pour Debian) :

  [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/qgis_plugin_folder_structure.png|alt=Screenshot: Isogeo plugin folder structure]]


## Pourquoi n'y a t'il aucune donnée dans mon plugin ?

Vérifier qu'au moins un partage alimente l'application : voir [la doc d'installation](https://github.com/isogeo/isogeo-plugin-qgis/wiki/Installation#proc%C3%A9dure-standard).

## Pourquoi aucun résultat n'est ajoutable ?



## Pourquoi mon service WMS ne s'affiche pas alors que sa légende est bien présente ?



## L'ajout de donnée prend-il en compte les fichiers de symbologie (.qlr) ?

Oui, si le qlr se nomme de la même façon que le fichier de la donnée source et est situé dans le même dossier.
