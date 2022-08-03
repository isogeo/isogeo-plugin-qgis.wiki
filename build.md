# Build and deploy

## Pipelines - *triggers* et actions

### Commit vers `master`

Chaque commit publié sur `master` ou sur une branche concernée par une pull request vers `master`, déclenche un *run* de la [pipeline Azure DevOps](https://dev.azure.com/isogeo/Plugin%20QGIS/_build?definitionId=13&_a=summary) comprennant :

* la mise en forme du code
* la compilation de l'interface graphique
* le packaging (via [`plugin_packager.py`](tools_dir))

### Tag dans `master`

Chaque commit étiqueté (tagged) publié sur `master`, déclenche un *run* de la [pipeline Azure DevOps](https://dev.azure.com/isogeo/Plugin%20QGIS/_build?definitionId=13&_a=summary) comprennant :

* la mise en forme du code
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

#### Si plusieurs branches de développement :

1. merge les PR correspondantes à la nouvelle version dans `master`

2. dans `master`, effectuer les tâches suivantes :

  * vérifier les traductions
  * vérifier que le code est nettoyé des logs de dev
  * formater le code avec `black` en utilisant les commandes suivantes :

    ```powershell
    python -m black --target-version=py37 --line-length 100 .\isogeo.py
    ```

    ```powershell
    python -m black --target-version=py37 --line-length 100 .\modules
    ```

    ```powershell
    python -m black --target-version=py37 --line-length 100 .\tools
    ```

    ```powershell
    python -m black --target-version=py37 --line-length 100 .\tests
    ```

    ```powershell
    python -m black --target-version=py37 --line-length 100 .\ui
    ```

  * corriger les erreurs indiquées par l'analyse statique (voir report dans la pipeline)
  * modifier le `metadata.txt` pour mettre à jour le changelog
  * modifier le `metadata.txt` pour indiquer la nouvelle version
  * modifier le `version.json`

3. récupérer le résultat de Packaging et tester l'installation via le zip, corriger si nécessaire

4. dans `master` créer un tag sur le dernier commit avec le nom de la prochaine version

  Commande exemple dans un terminal git, où `<HASH>` est le hash du commit et `<VERSION>` est le nom du tag:

  ```powershell  
  git tag -a <VERSION> <HASH>
  git push origin <VERSION>
  ```

#### Si une seule branche de développement :

1. dans la branche, effectuer les tâches suivantes :

  * vérifier les traductions
  * vérifier que le code est nettoyé des logs de dev
  * formater le code avec `black` en utilisant les commandes suivantes :

    ```powershell
    python -m black --target-version=py37 --line-length 100 .\isogeo.py
    ```

    ```powershell
    python -m black --target-version=py37 --line-length 100 .\modules
    ```

    ```powershell
    python -m black --target-version=py37 --line-length 100 .\tools
    ```

    ```powershell
    python -m black --target-version=py37 --line-length 100 .\tests
    ```

    ```powershell
    python -m black --target-version=py37 --line-length 100 .\ui
    ```

  * corriger les erreurs indiquées par l'analyse statique (voir report dans la pipeline)

2. intituler la PR "[*version*] *description*" ([par exemple](https://github.com/isogeo/isogeo-plugin-qgis/pull/390))

3. récupérer le résultat de packaging et tester l'installation via le zip, corriger si nécessaire

4. merge la PR dans `master`

5. récupérer le résultat de packaging et tester l'installation via le zip, corriger dans `master` si nécessaire

6. si la branche merge s’appelait *`version`*, il faudra [la supprimer en local](https://www.sebastien-gandossi.fr/blog/git-supprimer-une-branche-locale-ou-distante) avant de push le tag qu'on appellera également *`version`*

7. basculer dans `master` pour modifier le fichier `version.json`
   
8. toujours dans `master` modifier le fichier `metadata.txt` pour indiquer la nouvelle version et mettre à jour le *changelog*, nommer le commit "bumb version to *version*"

9.  taguer le commit "bump version to *version*" de l'étape précédente

    Commande exemple dans un terminal git, où `<HASH>` est le hash du commit et `<VERSION>` est le nom du tag :

    ```powershell  
    git tag -a <VERSION> <HASH>
    git push origin <VERSION>
    ```

### Releasing

1. récupérer dans la pipeline Azure DevOps la version packagée lors du *run* déclenché suite au push du tag dans master, il s'agit de l'archive `isogeo_search_engine.zip` présente dans l'*artifact* "PACKAGED_*version*_..."
2. se connecter avec le compte Isogeo sur le [dépôt en ligne des plugins QGIS Python](https://plugins.qgis.org/accounts/login/)
3. se rendre dans le [dépôt du plugin Isogeo](http://plugins.qgis.org/plugins/isogeo_search_engine/)
4. Manage > Add version > indiquer l'emplacement du zip packagé (récupéré pendant la dernière étape du packaging)
5. cocher la case "Experimental flag" s'il s'agit d'une beta
6. mettre le lien vers la release correspondante dans le changelog
7. cliquer sur save

Attendre la confirmation par mail.

### Déposer dans le Drive

Placer le zip utilisé pendant la mise en prod dans le dossier OneDrive "C:\Users\<USERNAME>\ISOGEO\Development - Documents\Extensions (Dossier Produit)\QGIS\\*version*".
