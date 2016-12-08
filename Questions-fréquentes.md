# Questions fréquentes

## Table des matières

<!-- toc -->

- [Comment signaler un comportement anormal ?](#comment-signaler-un-comportement-anormal-)
- [Pourquoi n'y a t'il aucune donnée dans mon plugin ?](#pourquoi-ny-a-til-aucune-donn%C3%A9e-dans-mon-plugin-)
- [Pourquoi aucun résultat n'est ajoutable ?](#pourquoi-aucun-r%C3%A9sultat-nest-ajoutable-)
- [Pourquoi mon service WMS ne s'affiche pas alors que sa légende est bien présente ?](#pourquoi-mon-service-wms-ne-saffiche-pas-alors-que-sa-l%C3%A9gende-est-bien-pr%C3%A9sente-)
- [L'ajout de donnée prend-il en compte les fichiers de symbologie (.qlr) ?](#lajout-de-donn%C3%A9e-prend-il-en-compte-les-fichiers-de-symbologie-qlr-)

<!-- tocstop -->

_______

## Comment signaler un comportement anormal ?

Si vous obtenez un message d'erreur ou bien vous constatez un comportement anormal, voici la procédure à suivre :

  - vérifier dans cette documentation si par hasard rien ne correspond à une explication du comportement constaté ;)
  - regarder l'onglet dédié à isogeo dans la fenêtre des messages de QGIS :

  [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/qgis_log_view_tab_isogeo_fr.png|alt=Screenshot: QGIS message log - Isogeo tab]]

Le problème persiste et signe ? Le (dys)fonctionnement est incompréhensible ?

Il faut alors [créer un ticket ici](https://github.com/isogeo/isogeo-plugin-qgis/issues) en joignant une capture de l'onglet de la fenêtre messages et *surtout le fichier log_isogeo_plugin.log* situé dans le dossier d'installation du plugin (`C:\Users\%USERNAME%\.qgis2\python\plugins` pour Windows ou `/home/$USER/.qgis2/python/plugins` pour Debian) :

  [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/qgis_plugin_folder_structure.png|alt=Screenshot: Isogeo plugin folder structure]]

## Pourquoi n'y a t'il aucune donnée dans mon plugin ?

Vérifier qu'au moins un partage alimente l'application : voir [la doc d'installation](https://github.com/isogeo/isogeo-plugin-qgis/wiki/Installation#proc%C3%A9dure-standard).

## Pourquoi aucun résultat n'est ajoutable ?

Pour qu'une donnée soit ajoutable à la carte (canevas cartographique selon le vocabulaire QGIS), il faut que des informations le permettant soient cataloguées dans la métadonnée. Pour en savoir plus, consulter [la section dédiée dans la documentation](https://github.com/isogeo/isogeo-plugin-qgis/wiki/Fonctionnalit%C3%A9s#crit%C3%A8res-pour-quune-donn%C3%A9e-soit-ajoutable).

## Pourquoi mon service WMS ne s'affiche pas alors que sa légende est bien présente ?

Il peut y avoir plusieurs raisons :

- le service WMS n'est pas conforme aux exigences de QGIS ;
- des caractères spéciaux sont présents dans certains des intitulés (titre, étiquettes légende...) et l'encodage n'est pas conforme ;
- le style par défaut de la couche du WMS contient une anomalie ;

## L'ajout de donnée prend-il en compte les fichiers de symbologie (.qlr) ?

Oui, si le qlr se nomme de la même façon que le fichier de la donnée source et est situé dans le même dossier.
