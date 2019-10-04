# Build and deploy

## Build

> TO DOC

## Deploy

### packager

* merge les PR correspondante à la nouvelle version dans master
* mettre à jour la branche [releasing](https://github.com/isogeo/isogeo-plugin-qgis/tree/releasing) depuis master : 
  toutes les tâches de préparation d'une nouvelle version (version dans metadata.txt, nettoyage du code : flake8,    black, static analisis)
* récupérer le résultat de Packaging the plugin() et tester l'installation via le zip, corriger si nécessaire
* copier coller cette check list dans la PR de releasing vers master : 
- [] vérifier les traductions
- [] vérifier quicksearch.json
- [] vérifier que le zip ne contient pas de dossier vide
- [] vérifier que le code est néttoyé des log de dev
* merge la PR de releasing vers master (si possible en mode squash) en la nommant "pre-release *version*"
* basculer dans master et taguer correspondant au merge de la PR "pre-release *version*" : 
  *commande de git**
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
