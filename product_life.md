# Gestion du produit

## Milestones

Les [issues](https://github.com/isogeo/isogeo-plugin-qgis/issues) à traiter sont réparties entre les différentes [milestones](https://github.com/isogeo/isogeo-plugin-qgis/milestones). Certaines de ces milestones correspondes à une future version du plugin QGIS. La [milestone "Not planned"](https://github.com/isogeo/isogeo-plugin-qgis/milestone/4) contient les issues dont le traitement n'est pas prioritaire ou en attente de plannification.


## Roadmap

Le projet ["Roadmap"](https://github.com/isogeo/isogeo-plugin-qgis/projects/1) permet d'organiser et de suivre le développement du plugin. En plus des 8 colonnes décrites dans les [Development Guidelines](http://help.isogeo.com/development-guidelines/methodology/product_management/), il contient la colonne **Needs to be funded - En attente de financement** contenant les issues correspondant à des fonctionnalités additionnelles dont le développement requiert un financement extérieur.

## Validation de la qualité

Le processus de recette est décrit [ici](http://help.isogeo.com/development-guidelines/methodology/product_management/). Dans le cas du plugin QGIS, la QA correspond à la dernière version packagée du plugin. Il s'agit d'un fichier `.zip` accessible depuis la [Pipeline Azure DevOps du plugin QGIS Isogeo](https://dev.azure.com/isogeo/Plugin%20QGIS/_build?definitionId=13). Pour y accéder :

1. Se rendre dans le dernier run de la pipeline :
  ![](_img_ADO_pipelie_runs.png)
2. Accéder aux "artifacts" générés pendant ce run :
  ![](_img_ADO_pipelie_lastrun_artifacts.png)
3. Téléchargr le fichier `isogeo_search_engine.zip` contenu dans l'artifact "PAKCAGE_master_..." :
  ![](_img_ADO_pipelie_lastrun_artifacts_download.png)

Il suffit ensuite d'[installer le plugin QGIS à partir de ce fichier `.zip`](http://help.isogeo.com/qgis/fr/appendices/use_cases.html) pour pouvoir tester les dernières évolutions.
