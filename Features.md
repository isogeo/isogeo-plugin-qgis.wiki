# Features

## Table of contents

<!-- toc -->

- [Search](#search)
  * [Semantic search](#semantic-search)
  * [Use contextual filters](#use-contextual-filters)
    + [Filter by keyword](#filter-by-keyword)
    + [Geographic filter](#geographic-filter)
    + [Filters](#filters)
- [Display and explore results](#display-and-explore-results)
  * [Order results](#order-results)
  * [Add data to the map canvas from the results](#add-data-to-the-map-canvas-from-the-results)
  * [Criteria](#criteria)
    + [Supported formats](#supported-formats)
      - [Vector files](#vector-files)
      - [Raster file](#raster-file)
      - [Spatial databases](#spatial-databases)
      - [Geographic webservices](#geographic-webservices)
    + [Other conditions](#other-conditions)
      - [Conditions to add a PostGIS table](#conditions-to-add-a-postgis-table)
      - [Conditions to add a file](#conditions-to-add-a-file)
      - [Conditions to add a geographic webservice](#conditions-to-add-a-geographic-webservice)
        * [Important information](#important-information)
  * [Display metadata](#display-metadata)
- [Advanced features](#advanced-features)
  * [Save quick searches](#save-quick-searches)
  * [Save default search](#save-default-search)
- [Settings](#settings)
  * [Change authentication keys](#change-authentication-keys)
  * [Get informations about share](#get-informations-about-share)

<!-- tocstop -->

_______


## Search

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/ui_tabs_main_search_empty_en.png|alt=Screenshot: UI with empty search]]

### Semantic search

The search bar is the first widget at the top left of the plugin window.

Metadata fields where terms are searched:: 
- title
- filename or table name
- abstract
- keywords
- INSPIRE themes

To know more about how does the Isogeo search engine works, [read the official online documentation](http://help.isogeo.com/en/features/inventory/search.html).

### Use contextual filters

#### Filter by keyword

To filter by keywords, check one or more in the dedicated drop-down list.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_options_keywords_en.png|alt=Screenshot]]

#### Geographic filter

To filter results on a geographical bounding box, pick a modality from the drop-down list.
It's possible to filter on:

- map canvas bounding box
- convex hull stored from an active layers

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_options_geographic_en.png|alt=Screenshot]]

By default, the geographical filter give all data which intersect with the bounding box selected. To change this behavior, choose a different operator in "Settings" tab, and then restart the search.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/settings_geographic_en.png|alt=Screenshot]]

#### Filters 

All others filters are operating the same way. The only exception is the filter on the available actions that need to be checked.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_options_actions_en.png|alt=Screenshot]]

Filters are contextualized: selecting one value update all drop-down lists.

___________

## Display and explore results

When a search is made (search terms or filter used), the number of results is updated and displayed in the orange button.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_show_en.png|alt=Screenshot]]

Clicking on this button displays search results in the table, 15 per 15 (pagination).

For each result, are displayed:

- the metadata title
- the last data update
- the geometry type
- available options to adda data to the map canvas (see below)

Two buttons allow navigation between different pages:

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_pagination_en.png|alt=Screenshot]]

### Order results

Une fois affichés, les résultats peuvent être triés.

Le tri par défaut est le tri par pertinence (voir [le détail du calcul du score](http://help.isogeo.com/en/features/inventory/search.html)). Il s'agit du tri recommandé lors de recherche textuelle.
Lorsqu'aucun texte n'est saisi dans la barre de recherche, le score de pertinence étant nul pour tous les résultats c'est alors le tri décroissant par date de création de la fiche de métadonnée qui est appliqué par défaut.

Les autres tris disponibles sont : 

- Ordre alphabétique
- Date de création de la métadonnée
- Date de dernière modification de la métadonnée
- Date de création de la donnée
- Date de dernière modification de la donnée

### Add data to the map canvas from the results

Pour ajouter une donnée à la carte, la colonne "Ajouter" liste les options possibles.

Il y a plusieurs cas de figure :

- La donnée ne peut pas être ajoutée : le fichier n'est pas disponible et il n'y a pas de services renseignés (ou ceux-ci sont mal renseignés).

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_addNot_en.png|alt=Screenshot]]

- La donnée peut être ajoutée d'une seule manière. Auquel cas, la colonne "Ajouter" ne comprend qu'un bouton. Au clic, la donnée sera ajoutée à la carte.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_addOk_one_en.png|alt=Screenshot]]

- La donnée peut être ajoutée de plusieurs manières différentes. Auquel cas, la colonne "Ajouter" comprend une liste déroulante permettant à l'utilisateur de choisir entre les différentes options.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_add_OK_multi_en.png|alt=Screenshot]]

### Criteria 

#### Supported formats

##### Vector files

- DXF
- DGN
- Esri FileGDB
- Esri shapefile
- MapInfo tab

##### Raster file

- ECW
- Esri ascii grid
- Geotiff
- Intergraph gdb
- JPEG
- PNG
- XYZ

##### Spatial databases

- Tables PostGIS

##### Geographic webservices

- Web Feature Service (WFS)
- Web Map Service (WMS)

#### Other conditions

##### Conditions to add a PostGIS table

Une table PostGIS pourra être ajoutée par le plugin dans les conditions suivantes : 

- La connexion à la base de données dans laquelle elle se trouve a été enregistrée dans QGIS
- L’option “Enregistrer le nom d’utilisateur et le mot de passe” a été choisie
- La fiche documentant la table PostGIS a été créée à partir du scan FME Isogeo. En créant une fiche manuellement dans https://app.isogeo.com, il est impossible de renseigner le champ *name* nécessaire à l’ajout de la table.

##### Conditions to add a file

Le chemin vers la donnée doit être rempli dans le champ *Emplacement de la donnée* sur https://app.isogeo.com. 
Ce chemin doit être accessible :
* par l'utilisateur ayant lancé QGIS (droits en lecture);
* depuis le poste sur lequel le plugin se trouve (en local ou via le réseau local).

##### Conditions to add a geographic webservice

Le plugin supporte les couches de services documentés automatiquement et associés aux métadonnées de données.  

Consulter [l'aide en ligne au sujet du recensement automatisé des services et de l'association couche de service / donnée cataloguée](http://help.isogeo.com/fr/features/inventory/md_services/srv_intro.html).

Il support également les URLs de couches de services renseignées manuellement dans la métadonnée. Si cette méthode (dépréciée) est utilisée :
- L’url doit contenir la base de l’url du service géographique
- Elle doit également contenir le nom de la couche du service à afficher.

Consulter [l'aide en ligne sur les syntaxes de documentation manuelle des couches de services](http://help.isogeo.com/fr/features/publish/webservices.html).

###### Important information

Si le titre de la couche comprend des caractères spéciaux ou des accents, il est possible que la couche ne puisse pas être affichée convenablement dans QGIS. Il s’agit d’un problème de gestion de l'encodage par l’API PyQGIS.

### Display metadata

Pour chaque résultat de recherche, la fiche de métadonnée complète peut être consultée au clic sur le titre.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/ui_detailed_metadata_en.png|alt=Screenshot]]

__________

## Advanced features

### Save quick searches

Toute recherche, quel que soit le nombre de filtres utilisés, peut être enregistrée sous un profil nommé. Une fois la recherche enregistrée, elle peut être exécutée sans avoir à agir sur les différents filtres.
Pour enregistrer une recherche : 

- Après avoir tapé du texte dans la barre de recherche et/ou agi sur les différents filtres, cliquer sur le bouton “Enregistrer la recherche”.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_quicksearch_save_button_en.png|alt=Screenshot]]

- Lui donner un nom dans la fenêtre qui apparait

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_quicksearch_save_popup_en.png|alt=Screenshot]]

- Choisir la recherche enregistrée dans la liste déroulante pour exécuter la recherche rapidement

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_quicksearch_pick_en.png|alt=Screenshot]]


### Save default search

Dans l'onglet "Paramètres", l’utilisateur peut configurer la recherche par défaut, à savoir la recherche qui s’exécute automatiquement au lancement du plugin. Par défaut, il s’agit d’une requête sans paramètres, renvoyant la totalité des données partagées avec le plugin.
Toute recherche peut être enregistrée comme recherche par défaut, dans l’onglet “Option”.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/settings_defaultSearch_en.png|alt=Screenshot]]

## Settings

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/ui_tabs_settings_en.png|alt=Screenshot]]

### Change authentication keys

Dans les paramètres, il est également possible de changer de compte, pour se connecter à une autre instance du plugin QGIS.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/settings_switch_api_en.png|alt=Screenshot]]

### Get informations about share

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/settings_shares_details_en.png|alt=Screenshot]]
