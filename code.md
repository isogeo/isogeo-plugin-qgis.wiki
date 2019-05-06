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

## Dossier `resources`

Médias utilisés dans l'interface graphique. Ils sont référencés dans le fichier `resources.qrc` utilisé par Qt dans Qt Designer notamment et servant de base à la version compilée `resources.py`.

## Dossier `tests`

Tests unitaires et leurs [fixtures](https://fr.wikipedia.org/wiki/Test_fixture).

## Dossier `tools`

Scripts et utilitaires pour le développement :

* `plugin_packager.py`: script Python qui nettoie les éventuels problèmes dans les fichiers XML d'interface Qt, récupère les fichiers utiles et les zippe en vue de la livraison d'une nouvelle version.

## Dossier `ui`

Fichiers d'interface graphique Qt, éditables dans Qt Designer.
