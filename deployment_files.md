# Fichiers de configuration du déploiement

- `azure-pipelines.yml`

    Fichier de configuration de la mise en forme du code, de la compilation de l'interface graphique, du packaging (via [`plugin_packager.py`](tools_dir)) et de la publication dans un [pipe Azure](https://dev.azure.com/isogeo/Plugin%20QGIS/_build?definitionId=13&_a=summary).

- `.travis.yml`

    Fichier de configuration des tests de déploiement du plugin (packaging et installation) avec [Travis CI](https://travis-ci.org/isogeo/isogeo-plugin-qgis?utm_medium=notification).
