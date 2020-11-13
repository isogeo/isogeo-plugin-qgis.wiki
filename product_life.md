# Gestion du produit

## Milestones

Les [issues](https://github.com/isogeo/isogeo-plugin-qgis/issues) à traiter sont réparties entre les différentes [milestones](https://github.com/isogeo/isogeo-plugin-qgis/milestones). Certaines de ces milestones correspondes à une future version du plugin QGIS. La [milestone "Not planned"](https://github.com/isogeo/isogeo-plugin-qgis/milestone/4) contient les issues dont le traitement n'est pas prioritaire ou en attente de plannification.


## Roadmap

Le projet ["Roadmap"](https://github.com/isogeo/isogeo-plugin-qgis/projects/1) permet d'organiser et de suivre le développement du plugin. Il est constitué de 9 colonnes : 
* **Needs to be funded - En attente de financement** contient les issues correspondant à des fonctionnalités additionnelle dont le développement requiert un financement extérieur.
* **Backlog** contient les issues appartenant à la [milestone "Not planned"](https://github.com/isogeo/isogeo-plugin-qgis/milestone/4).
* **2 colonnes To do** : afin de s'inscrire dans la Roadmap globale d'Isogeo qui se décline en trimestre, la Roadmap du plugin QGIS comporte deux colonnes **To do**:
  * **To do - *trimestre en cours*** contient les issues à traiter pendant le trimestre en cours.
  * **To do - *prochain trimestre*** contient les issues qui devront être traitée lors du trimestre suivant.
* **In Progress** contient les issues en cours de traitement.
* **Done** contient les issues traitées mais pas encore déployées.
* **Delivered (QA)** contient les issues dont le résultat du traitement est prêts pour la recette par un membre de l'équipe Isogeo.
* **Checked (recette)** contient les issues qui ont été recettée est validées par un membre de l'équipe Isogeo.
* **Delivered (production)** contient les issues déployées en production (une nouvelle version a été publiée) qui peuvent par conséquent être fermées.

## Validation de la qualité

Avant d'être publiées, les évolutions apportées par un développeur doivent être "recettées" par un de ses collaborateurs. pour procéder à la recette des issues placées dans la colonne **Delivered (QA)** de la ["Roadmap"](https://github.com/isogeo/isogeo-plugin-qgis/projects/1), ce collaborateur doit tester la dernière version packagée du plugin. Il s'agit d'un fichier `.zip` accessible depuis la [Pipeline Azure DevOps du plugin QGIS Isogeo](https://dev.azure.com/isogeo/Plugin%20QGIS/_build?definitionId=13). Pour y accéder :

1. Se rendre dans le dernier run de la pipeline :
  ![](_img_ADO_pipelie_runs.png)
2. Accéder aux "artifacts" générés pendant ce run :
  ![](_img_ADO_pipelie_lastrun_artifacts.png)
3. Téléchargr le fichier `isogeo_search_engine.zip` contenu dans l'artifact "PAKCAGE_master_..." :
  ![](_img_ADO_pipelie_lastrun_artifacts_download.png)

Il suffit ensuite d'[installer le plugin QGIS à partir de ce fichier `.zip`](http://help.isogeo.com/qgis/fr/appendices/use_cases.html) pour pouvoir tester les dernières évolutions.

Si l'évolution est validée pendant la recette, l'issue correspondante devra être déplacée dans la colonne **Checked (recette)** par le collaborateur. Le développeur devra ensuite la déplacer dans la colonne **Delivered (production)** une fois que la nouvelle version du plugin aura été publiée avant de fermer l'issue.

Si l'évolution n'est pas validée pendant la recette, le colaborateur devra indiquer ses remarques sous forme de commentaires dans l'issue correspondante. Il devra ensuite la remettre dans la colonne **To do - *trimestre en cours*** pour signaler au développeur qu'elle nécessite une autre phase de développement.
