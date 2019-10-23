# Structure du code

## Dossier `.vscode`

Configuration pour l'éditeur Visual Studio Code.

## Dossier `_user`

Contient les fichiers créés durant l'uilisation du plugin. Notamment :

- ### `paths_cache.json`

    Liste des chemins des dossiers qui ont été détectés comme inaccessibles lors de l'ajout à la carte. [Voir la documentation utilisateur](http://help.isogeo.com/qgis/fr/usage/display.html#add_criteria).

    Structure :

    ```json
    [
        "\\\\SIG\\Data\\SIG\\SIG_DATA_SERVICE\\DEMO\\Evenements\\GeoLittoral",
        "tests/fixtures"
    ]
    ```

- ### `quicksearches.json`

    Liste des recherches rapides enregistrées par l'utilisateur. [Voir la documentation utilisateur](http://help.isogeo.com/qgis/fr/usage/advanced/quicksearch.html).

    Structure :

    ```json
    {
        "_default": {
            "contact": null,
            "datatype": "type:dataset",
            "favorite": null,
            "format": null,
            "geofilter": null,
            "inspire": null,
            "license": null,
            "ob": "relevance",
            "od": "desc",
            "operation": "intersects",
            "owner": null,
            "srs": null,
            "text": "",
            "url": "https://v1.api.isogeo.com/resources/search?_limit=0&_offset=0"
        }
    }
    ```

## Dossier `docs`

Documentation sur le projet.

## Dossier `i18n`

Fichiers de traduction de l'interface graphique et du code.

Les fichiers `*.ts` sont générés par [Qt lupdate](https://doc.qt.io/qt-5/linguist-manager.html#using-lupdate) sur la base du fichier `isogeo_search_engine.pro`, puis édités avec Qt Linguist.

Les fichiers `*.qm` sont la version compilée des fichiers de traduction. Ils sont générés soit via l'interface de Qt Linguist, soit via [Qt lrelease](https://doc.qt.io/qt-5/linguist-manager.html#using-lrelease).

## Dossier `img`

Médias utilisés pour l'illustration de la documentation du dépôt : README, wiki, etc.
A ne pas confondre avec les médias contenus dans le dossier `resources` utilisés pour l'interface graphique.

## Dossier `modules`

Modules Python utilisés dans le projet.

- ### sous-dossier `isogeo-pysdk`

    Contient le package [**isogeo-pysdk**](https://github.com/isogeo/isogeo-api-py-minsdk/tree/master) utilisé dans les fichiers `modules.tools.py` et `modules.metadata_display.py`.

- ### sous-dossier `api`

  - #### `auth.py`

    Contient la classe **Authenticator** utilisée pour gérer les informations d'authentification fournies par l'utilisateur. Permet d'afficher le formulaire d'authentification et de lancer la vérification des informations renseignées par l'utilisateurs.
    Importé dans `.isogeo.py`.

  - #### `request.py`

    Contient la classe **ApiRequester** utilisée pour créer et envoyer des requêtes à l'API Isogeo et pour traiter ses réponses.
    Importé dans `.isogeo.py` et `.quick_search.py`

  - #### `shares.py`

    Contient la classe **SharesParser** utilisée pour mettre en forme les informations renvoyées par l'API Isogeo en réponse à une requête concernant les partages de l'application.
    Importé dans `.isogeo.py`

  - #### `reset_qsettings.py`

    Un script à lancer depuis la console Python de QGIS afin de supprimer le groupe "Isogeo" des paramètres de QGIS. Dans ce groupe sont stockées les informations d'authentifications renseignées par l'utilisateur. Le supprimer est une étape nécessaire pour simuler une première utilisation du plugin. Ce script est donc utilisé dans le cadre de test portant sur l'authentification auprès de l'API Isogeo.

- ### sous-dossier `layer`

  - #### `add_layer.py`

    Contient la classe **LayerAdder** utilisée pour ajouter une couche au caneva cartographique de QGIS via différentes options : un fichier, une table PostGis, un service OGc ou un service ESRI.
    Importé dans `.modules/results/display.py`.

  - #### `metadata_sync.py`

    Contient la classe **MetadataSynchronizer** utilisée pour remplir certains champs de la rubrique "Description" de l'onglet "QGIS Server" dans les propriétés d'une couche ajoutée via le plugin, à partir des la fiche de métadonnées correspond à cette couche.
    Importé dans `.modules/layer/add_layer.py`.

- ### sous-dossier `results`

  - #### `display.py`

    Contient la classe **ResultsManager** utilisée pour lister sous forme de tableau les fiches de métadonnées retournées par l'API Isogeo suite à une requête. Le tableau contient des informations sur les données décrites ainsi que des widgets permettant à l'utilisateur de consulter la fiche complète ou d'ajouter la couche correspondante au canevas cartographique de QGIS lorsque c'est possible.
    Utilisée dans `.modules/search_form.py`.

  - #### `cache.py`

    Contient la classe **CacheManager** utilisée pour gérer le cache des options d'ajout de couche au canevas.
    Utilisée dans `.modules/results/display.py`

- ### `matadata_display.py`

    Contient la classe **MetadataDisplayer** utilisée pour afficher des fiches de métadonnées Isogeo dans l'environnement graphique de QGIS. Permet de mettre en forme, au sein d'une fenêtre indépendante, les informations contenues dans la réponse de l'API Isogeo suite à une requête portant sur une fiche de métadonnée.
    Importée dans `.isogeo.py`.

- ### `search_form.py`

    Contient la classe **SearchFormManager** utilisée pour gérer le formulaire de recherche : actualisation des widgets, affichage des résultats (via **ResultsManager**), enregistrement des paramètres sélectionnés par l'utilisateur.
    Importée dans `.isogeo.py`.

- ### `quick_search.py`

    Contient la classe **QuickSearchManager** utilisée pour gérer l'enregistrement, le renommage et la suppression de recherches rapides.
    Importée dans `.modules/search_form.py`.

- ### `tools.py`

    Contient la classe **IsogeoPlgTools** utile pour une certaine variété d'étapes de fonctionnement du plugin. Cette classe est utilisée dans le fonctionnement de toutes les autres classes du projet (hors dossier `ui`)
    Importée dans `.isogeo.py`, `.modules/api/auth.py`, `.modules/api/shares.py`, `.modules/layer/add_layer.py`, `.modules/metadata_display.py`, `.modules/results/display.py`, `.modules/search_form.py`.

## Dossier `resources`

Médias utilisés dans l'interface graphique. Ils sont référencés dans le fichier `resources.qrc` utilisé par Qt dans Qt Designer notamment et servant de base à la version compilée `resources.py`.

## Dossier `tests`

- ### Les tests unitaires et leurs [fixtures](https://fr.wikipedia.org/wiki/Test_fixture)

- ### Le sous-dossier `dev`

    contenant des modules d'interface utilisateur fonctionnant avec PyQt pour interagir avec l'API Isogeo en lecture. Chaque module contient une documentation (fichier `doc.md`).

## Dossier `tools`

Scripts et utilitaires pour le développement :

- `plugin_packager.py`

    Script Python qui nettoie les éventuels problèmes dans les fichiers XML d'interface Qt, récupère les fichiers utiles et les zippe en vue de la livraison d'une nouvelle version.

## Dossier `ui`

Fichiers d'interface graphique Qt, éditables dans Qt Designer.
