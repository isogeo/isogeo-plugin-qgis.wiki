# Build and deploy

## Build

Chaque commit publié sur `master` ou sur une branche concernée par une pull request vers `master`, déclenche l'intégration continue sur Azure DevOps.

- Le fichier `azure-pipelines.yml` permet de configurer la mise en forme du code, la compilation de l'interface graphique et le packaging (via [`plugin_packager.py`](tools_dir)) dans un [pipe Azure](https://dev.azure.com/isogeo/Plugin%20QGIS/_build?definitionId=13&_a=summary).

- Le fichier `.travis.yml` permet de configurer les tests de déploiement du plugin (packaging et installation) avec [Travis CI](https://travis-ci.org/isogeo/isogeo-plugin-qgis?utm_medium=notification). L'environnement de tests (versions de QGIS et de Python) doit être mise à jour au fil de l'évolution du plugin en modifiant ce script.
  par exemple :
  
  ```yaml
  matrix:
    - QGIS_VERSION_TAG=release-3_4
  ```

  deviendra

  ```yaml
  matrix:
   - QGIS_VERSION_TAG=release-3_10
  ```

## Déploiement

Chaque commit étiqueté (tagged) publié sur `master`, déclenche l'intégration et le déploiement continus depuis Azure DevOps. En plus des taches listées précédemment, le fichier `azure-pipelines.yml` permet alors la création d'une [*GitHub Release*](https://github.com/isogeo/isogeo-plugin-qgis/releases) dans ce dépôt.

### Packager


#### Si plusieurs branches

1. merge les PR correspondantes à la nouvelle version dans `master`

2. créer la branche `releasing-*version*` (par exemple `releasing-3.2.0`) depuis `master` :

3. dans la branche `releasing-*version*`, effectuer les tâches de la check-list ci-dessous :

  ```markdown
  - [] vérifier les traductions
  - [] vérifier que le code est nettoyé des logs de dev
  - [] formater le code avec black
  - [] corriger les erreurs indiquées par l'analyse statique
  - [] vérifier le fichier `quicksearches.json` dans la version packagée dans le CI
  - [] modifier le `metadata.txt` pour indiquer la nouvelle version et mettre à jour le changelog
  ```

4. coller cette check-list dans la description de la PR de `releasing-*version*` vers `master` et intituler la PR "[*version*] pre-release"

5. récupérer le résultat de Packaging et tester l'installation via le zip, corriger si nécessaire

6. merge la PR "[*version*] pre-release" (si possible en mode squash) en nommant le commit "bump version to *version*"

7. basculer dans `master` et taguer le commit "bump version to *version*" correspondant au merge de la PR "[*version*] pre-release"

  Commande exemple dans un terminal git, où XXXXXX est la signature (hash) du commit :

  ```powershell  
  git tag -a 2.0.0-beta3 XXXXXXX -m "Version 2.0.0-beta3"
  git push origin 2.0.0-beta3
  ```

8. récupérer dans le CI la version packagée du commit tagué

#### Si une seule branche :

1. dans la branche, effectuer les tâches de la check-list ci-dessous :

  ```markdown
  - [] vérifier les traductions
  - [] vérifier que le code est nettoyé des logs de dev
  - [] formater le code avec black
  - [] corriger les erreurs indiquées par l'analyse statique
  - [] vérifier le fichier `quicksearches.json` dans la version packagée dans le CI
  - [] modifier le `metadata.txt` pour indiquer la nouvelle version et mettre à jour le changelog
  ```

2. intituler la PR "[*version*] *description*" ([par exemple](https://github.com/isogeo/isogeo-plugin-qgis/pull/390))

3. récupérer le résultat de packaging et tester l'installation via le zip, corriger si nécessaire

4. merge la PR dans `master`

5. si la branche merge s'appellait *`version`*, il faudra [la supprimer](https://www.sebastien-gandossi.fr/blog/git-supprimer-une-branche-locale-ou-distante) avant de push le tag qu'on appelera également *`version`*

6. récupérer le résultat de packaging et tester l'installation via le zip, corriger si nécessaire

7. basculer dans `master` modifier le fichier `metadata.txt` pour indiquer la nouvelle version et mettre à jour le *changelog*, nommer le commit "bumb version to *version*"

8. taguer le commit "bump version to *version*" de l'étape précédente

    Commande exemple dans un terminal git, où XXXXXX est la signature (hash) du commit :

    ```powershell  
    git tag -a 2.0.0-beta3 XXXXXXX -m "Version 2.0.0-beta3"
    git push origin 2.0.0-beta3
    ```

9. récupérer dans le CI la version packagée du commit tagué

### Mettre en prod

1. se connecter avec le compte Isogeo sur le [dépôt en ligne des plugins QGIS Python](https://plugins.qgis.org/accounts/login/)
2. se rendre dans le [dépôt du plugin Isogeo](http://plugins.qgis.org/plugins/isogeo_search_engine/)
3. Manage > Add version > indiquer l'emplacement du zip packagé (récupéré pendant la dernière étape du packaging)
4. cocher la case "Experimental flag" s'il s'agit d'une beta
5. mettre le lien vers la release correspondante dans le changelog
6. cliquer sur save

Attendre la confirmation par mail.
