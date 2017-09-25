# Fonctionnalités du plugin Isogeo pour QGIS

## Table des matières

<!-- toc -->

- [Rechercher](#rechercher)
  * [Recherche sémantique](#recherche-s%C3%A9mantique)
  * [Utiliser les filtres contextuels](#utiliser-les-filtres-contextuels)
    + [Filtre par mot-clé](#filtre-par-mot-cl%C3%A9)
    + [Filtre géographique](#filtre-g%C3%A9ographique)
    + [Filtres](#filtres)
- [Afficher les résultats](#afficher-les-r%C3%A9sultats)
  * [Trier les résultats](#trier-les-r%C3%A9sultats)
  * [Ajouter une donnée à la carte](#ajouter-une-donn%C3%A9e-%C3%A0-la-carte)
  * [Critères pour qu'une donnée soit ajoutable](#crit%C3%A8res-pour-quune-donn%C3%A9e-soit-ajoutable)
    + [Formats supportés](#formats-support%C3%A9s)
      - [Fichiers au format vecteur](#fichiers-au-format-vecteur)
      - [Fichiers au format raster](#fichiers-au-format-raster)
      - [Données stockées en base de données](#donn%C3%A9es-stock%C3%A9es-en-base-de-donn%C3%A9es)
      - [Services géographiques](#services-g%C3%A9ographiques)
    + [Autres conditions](#autres-conditions)
      - [Conditions pour ajouter une table PostGIS](#conditions-pour-ajouter-une-table-postgis)
      - [Conditions pour ajouter une donnée fichier](#conditions-pour-ajouter-une-donn%C3%A9e-fichier)
      - [Conditions pour ajouter une donnée via un service géographique](#conditions-pour-ajouter-une-donn%C3%A9e-via-un-service-g%C3%A9ographique)
        * [Note importante :](#note-importante-)
  * [Consulter la fiche de métadonnée](#consulter-la-fiche-de-m%C3%A9tadonn%C3%A9e)
- [Fonctionnalités avancées](#fonctionnalit%C3%A9s-avanc%C3%A9es)
  * [Enregistrer des recherches rapides](#enregistrer-des-recherches-rapides)
  * [Sauvegarder la recherche par défaut](#sauvegarder-la-recherche-par-d%C3%A9faut)
- [Paramètres](#param%C3%A8tres)
  * [Changer les clés d'authentification](#changer-les-cl%C3%A9s-dauthentification)
  * [Consulter les groupes de travail alimentant le plugin](#consulter-les-groupes-de-travail-alimentant-le-plugin)

<!-- tocstop -->

_______


## Rechercher

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/ui_tabs_main_search_empty_fr.png|alt=Screenshot: Interface avec recherche vide]]

### Recherche sémantique

La recherche textuelle s'effectue dans la barre de saisie de texte en haut à gauche de la fenêtre du plugin. 

Les termes saisis sont recherchés au sein : 
- du titre de la fiche de métadonnées
- du nom du fichier
- de son résumé
- de ses mots-clés
- de ses thèmes INSPIRE

Pour en savoir plus sur le fonctionnement du moteur de recherche Isogeo, [consulter l'aide en ligne](http://help.isogeo.com/fr/features/inventory/search.html).

### Utiliser les filtres contextuels

#### Filtre par mot-clé

Pour filtrer par mots-clés, cocher un ou plusieurs mots-clés dans la liste déroulante dédiée.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_options_keywords_fr.png|alt=Screenshot]]

#### Filtre géographique

Pour filtrer les résultats sur une emprise géographique, choisir une modalité dans la liste déroulante dédiée. 
On y trouve les possibilités de filtrer sur : 

- L'emprise actuelle de la carte
- L'enveloppe convexe des couches actuellement affichées

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_options_geographic_fr.png|alt=Screenshot]]

Par défaut, le filtre géographique remonte toute les données qui intersectent l'emprise considérée. 

Pour changer ce comportement, aller dans l'onglet "Paramètres", choisir un opérateur différent, puis relancer la recherche.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/settings_geographic_fr.png|alt=Screenshot]]

#### Filtres 

Tous les autres filtres sémantiques fonctionnent de la même manière (sélection d'une modalité dans une liste déroulante). La seule exception est le filtre sur les actions disponibles pour lequel les options souhaitées doivent être cochées.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_options_actions_fr.png|alt=Screenshot]]

Tous les filtres sont inter-dépendants (contextuels). Ainsi l'application d'un filtre fait évoluer les modalités disponibles dans toutes les listes déroulantes.
___________

## Afficher les résultats

Lors de la saisie de texte dans la barre de recherche et de l'action sur un filtre sémantique, le contenu des autres filtres se met à jour, et le nombre de résultats attendus s'affiche dans le bouton orange.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_show_fr.png|alt=Screenshot]]

Au clic sur ce bouton, les résultats de la recherche sont affichés dans le tableau des résultats, paginés de manière à ne jamais afficher plus de 15 résultats simultanément.

Pour chaque résultat, on trouve :

- le titre affecté à la fiche de métadonnée
- la date de dernière modification de la donnée
- une icône représentant son type de géométrie
- les modalités d'ajout disponibles pour cette donnée

Deux boutons sont consacrés à la navigation entre les différentes pages de résultats en bas du tableau :

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_pagination_fr.png|alt=Screenshot]]

### Trier les résultats

Une fois affichés, les résultats peuvent être triés.

Le tri par défaut est le tri par pertinence (voir [le détail du calcul du score](http://help.isogeo.com/fr/features/inventory/search.html#pertinence-)). Il s'agit du tri recommandé lors de recherche textuelle.
Lorsqu'aucun texte n'est saisi dans la barre de recherche, le score de pertinence étant nul pour tous les résultats c'est alors le tri décroissant par date de création de la fiche de métadonnée qui est appliqué par défaut.

Les autres tris disponibles sont : 

- Ordre alphabétique
- Date de création de la métadonnée
- Date de dernière modification de la métadonnée
- Date de création de la donnée
- Date de dernière modification de la donnée

### Ajouter une donnée à la carte

Pour ajouter une donnée à la carte, la colonne "Ajouter" liste les options possibles.

Il y a plusieurs cas de figure :

- La donnée ne peut pas être ajoutée : le fichier n'est pas disponible et il n'y a pas de services renseignés (ou ceux-ci sont mal renseignés).

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_addNot_fr.png|alt=Screenshot]]

- La donnée peut être ajoutée d'une seule manière. Auquel cas, la colonne "Ajouter" ne comprend qu'un bouton. Au clic, la donnée sera ajoutée à la carte.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_addOk_one_fr.png|alt=Screenshot]]

- La donnée peut être ajoutée de plusieurs manières différentes. Auquel cas, la colonne "Ajouter" comprend une liste déroulante permettant à l'utilisateur de choisir entre les différentes options.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_add_OK_multi_fr.png|alt=Screenshot]]

### Critères pour qu'une donnée soit ajoutable

#### Formats supportés

##### Fichiers au format vecteur 

- DXF
- DGN
- Esri FileGDB
- Esri shapefile
- MapInfo tab

##### Fichiers au format raster

- ECW
- Esri ascii grid
- Geotiff
- Intergraph gdb
- JPEG
- PNG
- XYZ

##### Données stockées en base de données

- Tables PostGIS

##### Services géographiques

- Web Feature Service (WFS)
- Web Map Service (WMS)
- Web Map Tile Service (WMTS)

#### Autres conditions

##### Conditions pour ajouter une table PostGIS

Une table PostGIS pourra être ajoutée par le plugin dans les conditions suivantes : 

- La connexion à la base de données dans laquelle elle se trouve a été enregistrée dans QGIS
- L’option “Enregistrer le nom d’utilisateur et le mot de passe” a été choisie
- La fiche documentant la table PostGIS a été créée à partir du scan FME Isogeo. En créant une fiche manuellement dans https://app.isogeo.com, il est impossible de renseigner le champ *name* nécessaire à l’ajout de la table.

##### Conditions pour ajouter une donnée fichier

Le chemin vers la donnée doit être rempli dans le champ *Emplacement de la donnée* sur https://app.isogeo.com. 
Ce chemin doit être accessible :
* par l'utilisateur ayant lancé QGIS (droits en lecture);
* depuis le poste sur lequel le plugin se trouve (en local ou via le réseau local).

##### Conditions pour ajouter une donnée via un service géographique

Le plugin supporte les couches de services documentés automatiquement et associés aux métadonnées de données.  

Consulter [l'aide en ligne au sujet du recensement automatisé des services et de l'association couche de service / donnée cataloguée](http://help.isogeo.com/fr/features/inventory/md_services/srv_intro.html).

Il supporte également les URLs de couches de services renseignées manuellement dans la métadonnée. Si cette méthode (dépréciée) est utilisée :
- L’url doit contenir la base de l’url du service géographique
- Elle doit également contenir le nom de la couche du service à afficher.

Consulter [l'aide en ligne sur les syntaxes de documentation manuelle des couches de services](http://help.isogeo.com/fr/features/publish/webservices.html).

###### Note importante : 

Si le titre de la couche comprend des caractères spéciaux ou des accents, il est possible que la couche ne puisse pas être affichée convenablement dans QGIS. Il s’agit d’un problème de gestion de l'encodage par l’API PyQGIS.

### Consulter la fiche de métadonnée

Pour chaque résultat de recherche, la fiche de métadonnée complète peut être consultée au clic sur le titre.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/ui_detailed_metadata_fr_general.png|alt=Screenshot]]

__________

## Fonctionnalités avancées

### Enregistrer des recherches rapides

Toute recherche, quel que soit le nombre de filtres utilisés, peut être enregistrée sous un profil nommé. Une fois la recherche enregistrée, elle peut être exécutée sans avoir à agir sur les différents filtres.
Pour enregistrer une recherche : 

- Après avoir tapé du texte dans la barre de recherche et/ou agi sur les différents filtres, cliquer sur le bouton “Enregistrer la recherche”.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_quicksearch_save_button_fr.png|alt=Screenshot]]

- Lui donner un nom dans la fenêtre qui apparait

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_quicksearch_save_popup_fr.png|alt=Screenshot]]

- Choisir la recherche enregistrée dans la liste déroulante pour exécuter la recherche rapidement

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_quicksearch_pick_fr.png|alt=Screenshot]]


### Sauvegarder la recherche par défaut

Dans l'onglet "Paramètres", l’utilisateur peut configurer la recherche par défaut, à savoir la recherche qui s’exécute automatiquement au lancement du plugin. Par défaut, il s’agit d’une requête sans paramètres, renvoyant la totalité des données partagées avec le plugin.
Toute recherche peut être enregistrée comme recherche par défaut, dans l’onglet “Option”.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/settings_defaultSearch_fr.png|alt=Screenshot]]

## Paramètres

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/ui_tabs_settings_fr.png|alt=Screenshot]]

### Changer les clés d'authentification

Dans les paramètres, il est également possible de changer de compte, pour se connecter à une autre instance du plugin QGIS.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/settings_switch_api_fr.png|alt=Screenshot]]

### Consulter les groupes de travail alimentant le plugin

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/settings_shares_details_fr.png|alt=Screenshot]]
