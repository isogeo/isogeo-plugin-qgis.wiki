Journal de bord de la migration du plugin de QGIS 2 à QGIS 3
=======

## Objectifs

Evaluer le travail à faire pour adapter le plugin pour la version 3 de QGIS à venir cette année. Détailler les étapes suivies pour la migration d'un point de vue d'un développeur classique de plugin pour QGIS.

## Ressources

* le [ticket du plugin Isogeo](https://github.com/isogeo/isogeo-plugin-qgis/issues/72)
* la [page du wiki de QGIS dédiée à la migration](https://github.com/qgis/QGIS/wiki/Plugin-migration-to-QGIS-3) : info minimale et que pour Debian ou des développeurs de QGIS (!=développeurs de plugnis pour QGIS)
* le [billet de blog de GIS for Thought](https://gisforthought.com/updating-a-plugin-from-qgis-2-to-qgis-3/) : plus complet et orienté développeurs de plugins
* le [tweet](https://twitter.com/geojulien/status/948547780531970048) de demadne d'informations

---

## Pas à pas

### Environnement de travail

* Windows 10 64 bits
* QGIS est installé avec l'installeur OSGeo4W de façon à disposer du de l'OSGeo shell

	![](https://raw.githubusercontent.com/isogeo/isogeo-plugin-qgis/master/img/migration/osgeo4w_shell.png)

* les commandes globales sont lancées dans Powershell dans lequel Git ([télécharger ici pour Windows](https://git-scm.com/download/win)) est accessible :

	![](https://raw.githubusercontent.com/isogeo/isogeo-plugin-qgis/master/img/migration/powershell_git.png)

### Installer les prérequis


1. Installer la version 3 de QGIS (en dév). Dans le shell OSGeo4W :

	```cmd
	setup
	```

2. Sélectionner "Advanced Install" > 

3. Sélectionner la version de dév de QGIS :

4. Sélectionner le package Python future :

	![](https://raw.githubusercontent.com/isogeo/isogeo-plugin-qgis/master/img/migration/install_future.png)

5. Une fois l'installation terminée, [télécharger les scripts de migration en cliquant ici](https://minhaskamal.github.io/DownGit/#/home?url=https://github.com/qgis/QGIS/tree/master/scripts).

