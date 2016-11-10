# Fonctionnalités
[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/interface.png|alt=Screenshot: Create and configure a share]]
## Rechercher

### Recherche sémantique

La recherche textuelle s'effectue dans la barre de saisie de texte en haut à gauche de la fenêtre du plugin. 
Les termes saisis sont recherchés au sein : 
- du titre de la fiche de métadonnées
- du nom du fichier
- de son résumé

### Utiliser les filtres contextuels

#### Filtre par mot-clé

Pour filtrer par mots-clés, cocher un ou plusieurs mots-clés dans la liste déroulante dédiée.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/keywords.png|alt=Screenshot]]

#### Filtre géographique

Pour filtrer les résultats sur une emprise géographique, choisir une modalité dans la liste déroulante dédiée. 
On y trouve les possibilités de filtrer sur : 
- L'emprise actuelle de la carte
- L'enveloppe convexe des couches actuellement affichées

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/geofiltre.png|alt=Screenshot]]

Par défaut, le filtre géographique remonte toute les données qui intersectent l'emprise considérée. 
Pour changer ce comportement, aller dans l'onglet "Paramètres", choisir un opérateur différent, puis relancer la recherche.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/operator.png|alt=Screenshot]]

#### Filtres 

Tous les autres filtres sémantiques fonctionnent de la même manière (sélection d'une modalité dans une lite déroulante). La seule exception est le filtre sur les actions disponibles pour lequel les options souhaitées doivent être cochées.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/actions.png|alt=Screenshot]]

___________

## Afficher les résultats

Lors de la saisie de texte dans la barre de recherche et de l'action sur un filtre sémantique, le contenu des autres filtres se met à jour, et le nombre de résultats attendus s'affiche dans le bouton orange.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/showresultats.png|alt=Screenshot]]

Au clic sur ce bouton, les résultats de la recherche sont affichés dans le tableau des résultats, paginés de manière à ne jamais afficher plus de 15 résultats simultanément.
Pour chaque résultat, on trouve :
- le titre affecté à la fiche de métadonnée
- la date de dernière modification de la donnée
- une icône représentant son type de géométrie
- les modalités d'ajout disponibles pour cette donnée

Deux boutons sont consacrés à la navigation entre les différentes pages de résultats

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/next_prev.png|alt=Screenshot]]

### Trier les résultats

Une fois affichés, les résultats peuvent être triés.
Le tri par défaut est le tri par pertinence. Il s'agit du tri recommandé lors de recherche textuelle.
Lorsqu'aucun texte n'est saisi dans la barre de recherche, les fiches ne peuvent pas être triées par pertinence, et le sont alors par date de création de la fiche de métadonnée. 
Les autres tris disponibles sont : 
- Ordre alphabétique
- Date de création de la métadonnée
- Date de dernière modification de la métadonnée
- Date de création de la donnée
- Date de dernière modification de la donnée

### Ajouter une donnée à la carte

Pour ajouter une donnée à la carte, la colonne "Ajouter" liste les options possibles. Il y a plusieurs cas de figure :
- La donnée ne peut pas être ajoutée : le fichier n'est pas disponible et il n'y a pas de services renseignés (ou ceux-ci sont mal renseignés).

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/cant_add.png|alt=Screenshot]]

- La donnée peut être ajoutée d'une seule manière. Auquel cas, la colonne "Ajouter" ne comprend qu'un bouton. Au clic, la donnée sera ajoutée à la carte.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/button_add.png|alt=Screenshot]]

- La donnée peut être ajoutée de plusieurs manières différentes. Auquel cas, la colonne "Ajouter" comprend une liste déroulante permettant à l'utilisateur de choisir entre les différentes options.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/cbb_add.png|alt=Screenshot]]

### Critères pour qu'une donnée soit ajoutable

#### Formats supportés

##### Fichiers au format vecteur 
- DXF
- DGN
- Esri filegdb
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
- Web Map Service (WMS)
- Web Feature Service (WFS)

#### Autres conditions

##### Conditions pour ajouter une table PostGIS

Une table PostGIS pourra être ajoutée par le plugin dans les conditions suivantes : 
- La connexion à la base de données dans laquelle elle se trouve a été enregistrée dans QGIS
- L’option “Enregistrer le nom d’utilisateur et le mot de passe” a été choisie
- La fiche documentant la table PostGIS a été créée à partir du scan FME Isogeo. En créant une fiche manuellement dans app.isogeo.com, il est impossible de renseigner l’un des champs nécessaire à l’ajout de la table. 

##### Conditions pour ajouter une donnée fichier

Le chemin vers la donnée doit être rempli dans le champs “Emplacement de la donnée” sur app.isogeo.com. 
Ce chemin doit être accessible depuis le poste sur lequel le plugin se trouve

##### Conditions pour ajouter une donnée via un service géographique

Le plugin supporte les services renseignés sur la fiche via l’ancienne méthode (url saisie à la main dans les ressources de la fiche de métadonnées) ainsi que via la nouvelle méthode d’association (une des couches d’un service géographique a été associé dans app.isogeo.com à la fiche de métadonnées).

Si l’ancien système a été utilisé :
- L’url doit contenir la base de l’url du service géographique
- Elle doit également contenir le nom de la couche du service à afficher

###### Note importante : 
Si le titre de la couche comprend des caractères spéciaux ou des accents, il est possible que la couche ne puisse pas être affichée convenablement dans QGIS. Il s’agit d’un problème de l’API python du logiciel PyQGIS. 

### Consulter la fiche de métadonnée
Pour chaque résultat de recherche, la fiche de métadonnée complète peut être consultée au clic sur le titre.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/mddetails.png|alt=Screenshot]]

__________

## Fonctionnalités avancées

### Enregistrer des recherches rapides

Toute recherche, quelle que soit le nombre de filtres utilisés, peut être enregistrée sous un profil nommé. Une fois la recherche enregistrée, elle peut être exécutée sans avoir à agir sur les différents filtres.
Pour enregistrer une recherche : 
- Après avoir tapé du texte dans la barre de recherche et/ou agit sur les différents filtres, cliquer sur le bouton “enregistrer la recherche”.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/save.png|alt=Screenshot]]

- Lui donner un nom dans la fenêtre qui apparait

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/name.png|alt=Screenshot]]

- Choisir la recherche enregistrée dans la liste déroulante pour exécuter la recherche rapidement

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/quicksearch.png|alt=Screenshot]]


### Sauvegarder la recherche par défaut

Dans l'onglet "Paramètres", l’utilisateur peut paramétrer la recherche par défaut du plugin, à savoir la recherche qui s’exécute automatiquement au lancement du plugin. Par défaut, il s’agit d’une requête sans paramètres, renvoyant la totalité des données partagées avec le plugin.
Toute recherche peut être enregistrée comme recherche par défaut, dans l’onglet “Option”.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/default.png|alt=Screenshot]]

## Paramètres

### Changer les clés d'authentification

Dans les paramètres, il est également possible de changer de compte, pour se connecter à une autre instance du plugin QGIS.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/changeuser.png|alt=Screenshot]]

### 
