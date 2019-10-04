# Build and deploy

## Build

> TO DOC

## Deploy

### packager

* merge les PR correspondantes à la nouvelle version dans master

* mettre à jour la branche  depuis master : 
```powershell
>git merge master
```
* dans la branche [releasing](https://github.com/isogeo/isogeo-plugin-qgis/tree/releasing), effectuer les tâches de la check list ci-dessous : 

 `- [] vérifier les traductions`

 `- [] vérifier quicksearch.json`

 `- [] vérifier que le zip ne contient pas de dossier vide`

 `- [] vérifier que le code est nettoyé des logs de dev`

 `- [] formater le code avec black

 `- [] corriger les erreurs indiquée par l'analyse statique

 `- [] modifier le metadata.txt pour indiquer la nouvelle version`

* copier coller cette check list dans la PR de releasing vers master :  

* récupérer le résultat de Packaging et tester l'installation via le zip, corriger si nécessaire

* merge la PR de releasing vers master (si possible en mode squash) en la nommant "pre-release *version*"

* basculer dans master et taguer le commit correspondant au merge de la PR "pre-release *version*" : 
```powershell  
git tag -a 2.0.0-beta3 8329a6f82dcc36779000ee493cb51bb65dad1126 -m "Version 2.0.0-beta3"
```
* récupérer dans le CI la version packagée du commit tagé

### publier

* aller là https://plugins.qgis.org/accounts/login/
* se connecter avec le compte isogeo (kp_dev)
* http://plugins.qgis.org/plugins/isogeo_search_engine/
* manage > add version > indiquer l'emplacement du zip packagé (réccupéré pendant la dernière étape du packaging)
* cocher la case "Experimental flag" s'il s'agit d'une beta
* mettre le lien vers la release correspondante dans le changelog
* cliquer sur save

Attendre la confirmation par mail.
