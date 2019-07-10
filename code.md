# Structure du code

## Dossier `.vscode`

Configuration pour l'éditeur Visual Studio Code.

## Dossier `_user`

Contient les fichiers créés durant l'uilisation du plugin. Notamment :

### paths_cache.json

Liste des chemins des dossiers qui ont été détectés comme inaccessibles lors de l'ajout à la carte. [Voir la documentation utilisateur](http://help.isogeo.com/qgis/fr/usage/display.html#add_criteria).

Structure :

```json
[
    "\\\\SIG\\Data\\SIG\\SIG_DATA_SERVICE\\DEMO\\Evenements\\GeoLittoral",
    "tests/fixtures"
]
```

### quicksearches.json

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

### `isogeo-pysdk`

Contient le package [**isogeo-pysdk**](https://github.com/isogeo/isogeo-api-py-minsdk/tree/master) utilisé dans les fichiers `modules.tools.py` et `modules.metadata_display.py`.

### `api.py`

Contient la classe **IsogeoPlgApiMngr** utile pour s'authentifier auprès de l'API Isogeo et gérer les informations d'authentification fournies par l'utilisateur. Permet d'afficher le formulaire d'authentification et de vérifier la validité des informations renseignées par l'utilisateurs.

Utilisée dans `.modules.metadata_display.py` et `.isogeo.py`.

### `matadata_display.py`

Contient la classe **MetadataDisplayer** utile pour afficher des fiches de métadonnées Isogeo dans l'environnement graphique de QGIS. Permet de mettre en forme, au sein d'une fenêtre indépendante, les informations contenues dans la réponse de l'API Isogeo suite à une requête portant sur une fiche de métadonnée.

Utilisée dans `.isogeo.py`.

### `results.py`

Contient la classe **ResultsManager** utile pour lister sous forme de tableau les fiches de métadonnées retournées par l'API Isogeo suite à une requête. Le tableau contient des informations sur les fiches ainsi que des widgets permettant à l'utilisateur de consulter la fiche complète ou d'ajouter la couche correspondante au canevas cartographique de QGIS lorsque c'est possible.

Utilisée dans `.isogeo.py`.

### `tools.py`

Contient la classe **IsogeoPlgTools** utile pour une certaine variété d'étapes de fonctionnement du plugin. Cette classe est utilisée dans le fonctionnement de toutes les autres classes du projet (hors dossier `ui`)

Utilisée dans `.modules.api.py`, `.modules.results.py`, `.modules.url_builder.py`, `.modules.metadata_display.py`, et `.isogeo.py`.

### `url_builder.py`

Contient la classe **UrlBuilder** utile pour ajouter des couches décrites par une fiche de métadonnées dans le canevas cartographique de QGIS via une base de données PostGIS, un service OGC ou un service ESRI.

Utilisée dans `.modules.metadata_display.py`, `.modules.results.py` et `.isogeo.py`.

## Dossier `resources`

Médias utilisés dans l'interface graphique. Ils sont référencés dans le fichier `resources.qrc` utilisé par Qt dans Qt Designer notamment et servant de base à la version compilée `resources.py`.

## Dossier `tests`

Contient :

* Les tests unitaires et leurs [fixtures](https://fr.wikipedia.org/wiki/Test_fixture)

* Le sous-dossier `dev` contenant des modules d'interface utilisateur fonctionnant avec PyQt pour interagir avec l'API Isogeo en lecture. Chaque module contient une documentation (fichier `doc.md`).

## Dossier `tools`

Scripts et utilitaires pour le développement :

* `plugin_packager.py`: script Python qui nettoie les éventuels problèmes dans les fichiers XML d'interface Qt, récupère les fichiers utiles et les zippe en vue de la livraison d'une nouvelle version.

## Dossier `ui`

Fichiers d'interface graphique Qt, éditables dans Qt Designer.
