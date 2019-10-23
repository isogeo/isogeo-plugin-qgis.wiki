# Dossier `_user`

Contient les fichiers créés durant l'uilisation du plugin. Notamment :

- ## `cache.json`

    Liste des chemins des dossiers qui ont été détectés comme inaccessibles lors de l'ajout à la carte. [Voir la documentation utilisateur](http://help.isogeo.com/qgis/fr/usage/display.html#add_criteria).

    Structure :

    ```json
    [
        {
            "files": [
                "\\\\SIG\\Data\\SIG\\SIG_DATA_SERVICE\\DEMO\\Evenements\\GeoLittoral", "tests/fixtures"
            ],
            "PostGIS": [],
            "services": []
        }
    ]
    ```

- ## `quicksearches.json`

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
