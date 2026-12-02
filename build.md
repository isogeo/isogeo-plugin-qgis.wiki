# Build and deploy

## Pipelines - *triggers* et actions

### Commit vers `master`

Chaque commit publié sur `master` ou sur une branche concernée par une pull request vers `master`, déclenche un *run* de la [pipeline Azure DevOps](https://dev.azure.com/isogeo/Plugin%20QGIS/_build?definitionId=13&_a=summary) comprennant :

* l'analyse statique du code (flake8)
* la compilation de l'interface graphique
* le packaging (via [`plugin_packager.py`](tools_dir))

La pipeline ne reformate pas le code : le zip contient les fichiers Python tels qu'ils sont dans le dépôt.

### Tag dans `master`

Chaque commit étiqueté (tagged) publié sur `master`, déclenche un *run* de la [pipeline Azure DevOps](https://dev.azure.com/isogeo/Plugin%20QGIS/_build?definitionId=13&_a=summary) comprennant :

* l'analyse statique du code (flake8)
* la compilation de l'interface graphique
* le packaging (via [`plugin_packager.py`](tools_dir))
* la création d'une GitHub Release

Il faut donc créer un tag dans master pour "publier" sur GitHub.

<!-- Le fichier `.travis.yml` permet de configurer les tests de déploiement du plugin (packaging et installation) avec [Travis CI](https://travis-ci.org/isogeo/isogeo-plugin-qgis?utm_medium=notification). L'environnement de tests (versions de QGIS et de Python) doit être mise à jour au fil de l'évolution du plugin en modifiant ce script.
  par exemple :
  
  ```yaml
  matrix:
    - QGIS_VERSION_TAG=release-3_4
  ```

  deviendra

  ```yaml
  matrix:
   - QGIS_VERSION_TAG=release-3_10
  ``` -->

## Étapes de la publication

### pré-releasing

1. dans la branche de développement, effectuer les tâches suivantes :

    > La pipeline Azure DevOps (`azure-pipelines.yml`) recompile elle-même les traductions (`pylupdate5` puis `lrelease` pour les 4 langues) et les ressources graphiques (`pyrcc5`, avec la correction de l'import) avant chaque packaging : le zip publié ne dépend pas des fichiers compilés en local. Les deux tâches ci-dessous ne servent qu'à garder à jour les fichiers versionnés, utilisés quand on lance le plugin depuis le dépôt (développement, recette automatisée). Elles ne sont à faire que dans les cas indiqués.

    * mettre à jour les traductions, **uniquement si des chaînes traduisibles ont été ajoutées ou modifiées** (`self.tr("...")` dans le code Python, textes des fichiers `.ui`) :

        * lancer la commande suivante pour mettre à jour les fichiers `i18n\*.ts` :

            ```powershell
            pylupdate5 -noobsolete -verbose isogeo_search_engine.pro
            ```

            Si la sortie indique `0 new` pour chaque langue, il n'y a rien à traduire : les fichiers `.ts` ne changent alors que par des numéros de lignes, on peut annuler ces modifications (`git restore i18n`) et passer à la suite.

        * ouvrir chacun des fichiers `i18n\isogeo_search_engine_*.ts` (fr, en, es, pt_BR) dans Qt Linguist, traduire les nouvelles chaînes et enregistrer.

        * compiler les 4 fichiers `.ts` en `.qm` (dans l'environnement virtuel) :

            ```powershell
            qt5-tools lrelease .\i18n\isogeo_search_engine_fr.ts
            qt5-tools lrelease .\i18n\isogeo_search_engine_en.ts
            qt5-tools lrelease .\i18n\isogeo_search_engine_es.ts
            qt5-tools lrelease .\i18n\isogeo_search_engine_pt_BR.ts
            ```

        * commiter les fichiers `.ts` et `.qm` modifiés.

    * compiler les ressources graphiques, **uniquement si `resources.qrc` ou une image du dossier `resources/` a changé** :

        * lancer la commande suivante :

            ```powershell
            pyrcc5 resources.qrc -o resources_rc.py
            ```

        * remplacer la ligne 9 de `resources_rc.py`, `from PyQt5 import QtCore`, par `from qgis.PyQt import QtCore` (sans cette correction, le plugin ne se charge pas sous QGIS 4), sans rien modifier d'autre dans ce fichier, puis le commiter.

        Sans changement des ressources, `pyrcc5` produit un fichier qui diffère de la version versionnée (ordre des données, import de la ligne 9) sans rien apporter : ne pas le commiter, l'annuler avec `git restore resources_rc.py`.

    * vérifier que le code est nettoyé des logs de dev

    * formater avec `black` les fichiers Python modifiés, avec la configuration du projet (Python 3.7, 100 colonnes). La pipeline ne reformate plus le code : ce qui est commité est exactement ce qui est livré. Se limiter aux fichiers modifiés évite de reformater tout le dépôt :

      ```powershell
      python -m black --target-version=py37 --line-length 100 <fichiers modifiés>
      ```

    * corriger les erreurs indiquées par l'analyse statique (voir report dans la pipeline)

    * vérifier que la version passera le scan de sécurité de plugins.qgis.org, qui bloque une version dès qu'il trouve un seul problème bandit ou detect-secrets dans le zip. Le script suivant construit le zip comme la pipeline et le scanne avec les règles actives du site ; il doit afficher `PASSED` :

      ```powershell
      .venv\Scripts\python.exe tools\qgis_security_scan.py
      ```

      Il nécessite `bandit` et `detect-secrets` dans l'environnement virtuel (`python -m pip install bandit detect-secrets`). Pour un faux positif, ajouter `# nosec <ID>` (bandit) ou `# pragma: allowlist secret` (detect-secrets) sur la ligne signalée, puis relancer le script.

2. intituler la PR "[*version*] *description*" ([par exemple](https://github.com/isogeo/isogeo-plugin-qgis/pull/390))

3. récupérer le résultat de packaging et tester l'installation via le zip, corriger si nécessaire

4. merge la PR dans `master`

5. récupérer le résultat de packaging et tester l'installation via le zip, corriger dans `master` si nécessaire

6. si la branche merge s’appelait *`version`*, il faudra [la supprimer en local](https://www.sebastien-gandossi.fr/blog/git-supprimer-une-branche-locale-ou-distante) avant de push le tag qu'on appellera également *`version`*

7. basculer dans `master` pour modifier le fichier `version.json`
   
8. toujours dans `master` modifier le fichier `metadata.txt` pour :

    * indiquer la nouvelle version
    * mettre à jour le *changelog*
    * mettre à jour le flag `experimental` si nécessaire

9. nommer le *commit* de modification du fichier `metadata.txt` "bumb version to *version*"

10. taguer le *commit* "bump version to *version*" de l'étape précédente

    Commande exemple dans un terminal git, où `<HASH>` est le *hash* du *commit* et `<VERSION>` est le nom du tag :

    ```powershell  
    git tag -a <VERSION> <HASH>
    git push origin <VERSION>
    ```

### Releasing

1. récupérer dans la pipeline Azure DevOps la version packagée lors du *run* déclenché suite au *push* du *tag* dans `master`, il s'agit de l'archive `isogeo_search_engine.zip` présente dans l'*artifact* "PACKAGED_*version*_..."
2. se connecter avec le compte Isogeo sur le [dépôt en ligne des plugins QGIS Python](https://plugins.qgis.org/accounts/login/)
3. se rendre dans le [dépôt du plugin Isogeo](http://plugins.qgis.org/plugins/isogeo_search_engine/)
4. Manage > Add version > indiquer l'emplacement du zip packagé (récupéré pendant la dernière étape du packaging)
5. cocher la case "Experimental flag" s'il s'agit d'une beta
6. mettre le lien vers la release correspondante dans le changelog
7. cliquer sur *save*

Attendre la confirmation par mail.

### Déposer dans le Drive

Placer le zip utilisé pendant la mise en prod dans le dossier OneDrive "C:\Users\<USERNAME>\ISOGEO\Development - Documents\Extensions (Dossier Produit)\QGIS\\*version*".
