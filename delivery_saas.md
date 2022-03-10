# Livraison SAAS

## QA

Il est parfois nécessaire de livrer une version non-publiée à un client pour valider qu'une modification ou qu'un correctif fonctionne dans son environnement. Le `.zip` correspondant sera déposé par le développeur dans le Sharepoint "Development" (dans "Extensions (Dossier Produit)\QGIS\\*version_en_développement*\\QA\isogeo_search_engine.zip").

## Standard

La dernière version de PROD est publiée sur la [plateforme en ligne des extensions pour QGIS](https://plugins.qgis.org/plugins/isogeo_search_engine/). Une fois approuvée, cette version peut être installée en passant par le gestionnaire des extensions QGIS (Menu "Extensions" > "Installer/Gérer les extensions"):

* depuis l'onglet "Non installées" si aucune autre version du plugin n'a été installée avant:

  !["Première installation du plugin QGIS Isogeo"](_img_install_plugin_first_time.png)

* depuis l'onglet "Mises à jour disponibles" si une version plus ancienne est déjà installée

  !["Mise à jour du plugin QGIS Isogeo"](_img_update_plugin.png)

Il est également possible de transmettre aux clients le `.zip` correspondant qui aura été déposé par le développeur dans le Sharepoint "Development" (dans "Extensions (Dossier Produit)\QGIS\\*version_en_prod*\\isogeo_search_engine.zip"). Ils pourront ensuite installer le plugin à partir du `.zip` depuis l'onglet "Installer depuis un ZIP" du gestionnaire des extensions QGIS.

!["Installation du plugin QGIS Isogeo à partir d'un ZIP"](_img_install_plugin_from_zip.png)

> L'installation à partir d'un `.zip` peut s'avérer très intéressante dans certaines situations comme l'explique [cette rubrique de l'aide en ligne](https://help.isogeo.com/qgis/fr/appendices/zip_deployment.html).
