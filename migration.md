# Journal de bord de la migration du plugin de QGIS 2 à QGIS 3

## Objectifs

Evaluer le travail à faire pour adapter le plugin pour la version 3 de QGIS à venir cette année. Détailler les étapes suivies pour la migration d'un point de vue d'un développeur classique de plugin pour QGIS.

## Ressources

* le [ticket du plugin Isogeo](https://github.com/isogeo/isogeo-plugin-qgis/issues/72)
* la [page du wiki de QGIS dédiée à la migration](https://github.com/qgis/QGIS/wiki/Plugin-migration-to-QGIS-3) : info minimale et que pour Debian ou des développeurs de QGIS (!=développeurs de plugnis pour QGIS)
* le [billet de blog de GIS for Thought](https://gisforthought.com/updating-a-plugin-from-qgis-2-to-qgis-3/) : plus complet et orienté développeurs de plugins
* le [tweet](https://twitter.com/geojulien/status/948547780531970048) de demadne d'informations
* l'article http://www.opengis.ch/2018/04/13/porting-qgis-plugins-to-api-v3-strategy-and-tools/

---

## Pas à pas

### Environnement de travail

* Windows 10 64 bits
* QGIS est installé avec l'installeur OSGeo4W de façon à disposer du de l'OSGeo shell

    ![](_img_osgeo4w_shell.png)

* les commandes globales sont lancées dans Powershell dans lequel Git ([télécharger ici pour Windows](https://git-scm.com/download/win)) est accessible :

    ![](_img_powershell_git.png)

**Consulter [Développement>Environnement](development) pour plus de détails.**

### Installer les prérequis

1. Installer la version 3 de QGIS (en dév). Dans le shell OSGeo4W :

    ```cmd
    setup
    ```

2. Sélectionner "Advanced Install" > 

3. Sélectionner la version de dév de QGIS :

4. Sélectionner le package Python future :

    ![](_img_install_future.png)

L5. Lancer l'installation

### Installer pip

Dans le shell OSGeo4W :

```cmd
python3 -m pip install -U pip setuptools wheel future qgis2to3
python3 -m pip install pb_tool
```

## Objectifs prioritaire : Rendre le plugin compatible avec la version 3 de QGIS

**Faire la transition :**

* de Python2 vers Python3
* de PyQt4 vers PyQt5
* de PyQGIS2 vers PyQGIS3

### Travail préliminaire

Il s'agit des tâches à accomplir avant de **pouvoir activer le plugin dans QGIS3**.

#### 1- Rendre le plugin reconnaissable par QGIS3

Pour que QGIS3 reconnaisse le plugin comme potentiellement compatible, le fichier [`metadata.txt`](https://github.com/isogeo/isogeo-plugin-qgis/blob/qgis3/metadata.txt) doit être modifié. Il doit y être indiqué que le plugin est compatible avec la version de QGIS dans laquelle on cherche à l'activer : "qgisMinimumVersion=3.0" et "qgisMaximumVersion=3.99".

#### 2- Les imports

Les 3 transitions présentées plus haut impliquent en premier lieu d'adapter les dépendances aux évolutions des librairies utilisées par le plugin. Certaines classes ont été renommées, supprimées ou déplacées d'un module à un autre. Si les dépendances ne sont pas corrigées et qu'on cherche à importer un module qui n'existe plus, l'activation du plugin dans QGIS3 est impossible.

Exemples :

* Python2 vers Python3 :

  ```python
  from urllib import getproxies, unquote, urlencode
  from urlparse import urlparse
  ```

  devient

  ```python
  from urllib.request import getproxies, unquote
  from urllib.parse import urlencode, urlparse
  ```

* PyQt4 vers PyQt5 :

  ```python
  from qgis.PyQt.QtGui import QComboBox
  ```

  devient

  ```python
  from qgis.PyQt.QtWidgets import QComboBox
  ```

* PyQGIS2 vers PyQGIS3 :

  ```python
  from qgis.core import QgsDataSourceURI
  ```

  devient

  ```python
  from qgis.core import QgsDataSourceUri
  ```

#### 3- L'interface utilisateur

Il est nécessaire de recompiler les fichier `.ui` de l'interface pour obtenir des fichiers `.py` compatibles avec QGIS3. Pour ce faire, les commandes de compilation (voir [`make.bat`](https://github.com/isogeo/isogeo-plugin-qgis/blob/qgis3/make.bat)) doivent être adaptées. Il s'agit de faire appel aux outils de compilation de Qt5 (accessibles après avoir établi l'environnement de développement) afin d'obtenir des fichiers `.py` faisant appel à PyQt5.

### Compatibilité

Une fois que les étapes précédentes ont été accomplies, l'interface utilisateur du plugin s'affiche dans QGIS3 mais le plugin ne fonctionne pas. La sollicitation des widgets entraîne des erreurs, souvent dues à une mauvaise utilisation des librairies (de PyQt5 et PyQGIS3 notamment). 

Pour rendre le plugin compatible, il reste à modifier le code en adaptant l'utilisation des librairies à leurs évolutions. Pour ce faire :

* Recourir sans modération aux **ressources en lignes** :
  
  * [documentation de PyQGIS3](https://qgis.org/pyqgis/3.4/index.html#) et [inventaires des breaks](https://qgis.org/api/api_break.html) entre les versions 2 et 3

  * [documentations de Qt5](https://doc.qt.io/qt-5/classes.html) et de [PyQt5](https://www.riverbankcomputing.com/static/Docs/PyQt5/index.html)
  
  * [*quick tips* spécialisés](https://gis-ops.com/qgis-3-plugins-signals-slots/)

* Faire des [**tests** en dehors de l'environnement de Qgis](https://github.com/isogeo/isogeo-plugin-qgis/issues/185) lorsque [c'est nécessaire](https://github.com/isogeo/isogeo-plugin-qgis/issues/184). Les modules présents dans `tests/dev` furent en partie développés pour tester l'utilisation de PyQt5.

* Abondance de **log** ne nuit pas

## Rendre le plugin plus facile à maintenir

### Modulariser le plugin étape par étape

#### [Modularisation 1 - ajout de couches, synchronisation des métadonnées, recherches rapides](https://github.com/isogeo/isogeo-plugin-qgis/pull/211)

#### [Modularisation 2 - système de cache de l'ajout de couches](https://github.com/isogeo/isogeo-plugin-qgis/pull/212)

#### [Modularisation 3 - intercations avec l'API Isogeo](https://github.com/isogeo/isogeo-plugin-qgis/pull/213)

#### [Modularisation 4 - propriétés de l'application](https://github.com/isogeo/isogeo-plugin-qgis/pull/216)

#### [Modularisation 5 - formulaire de recherche](https://github.com/isogeo/isogeo-plugin-qgis/pull/217)

### Tester et documenter le plugin pour le rendre plus facile à maintenir

TO DOC
