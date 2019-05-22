# Build and deploy

## Cloner le dépôt sous Windows

``` powershell
git clone https:url/du/depot futur/emplacement/du/depot --branch branche_a_cloner
```

### Exemple de commande à exécuter 

``` powershell
git clone https://github.com/isogeo/isogeo-plugin-qgis.git C:\Users\Adminstrateur\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins\isogeo_plugin --branch qgis3
```

#### L'URL du dépôt GitHub du plugin

``` powershell
https://github.com/isogeo/isogeo-plugin-qgis.git
```

Cette partie de la commande ne changera pas, il s'agit de l'URL obtenu via le bouton "Clone or download" de l'onglet "<>Code".

#### L'emplacement où cloner le dépôt sur l'ordinateur

``` powershell
C:\Users\Adminstrateur\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins\isogeo_plugin
```

Ici, il s'agit de cloner le dépôt dans le dossier contenant les plugins de QGIS3. Pour ce faire, on indique le chemin jusqu'à ce dossier ainsi que le nom du sous-dossier qui sera créé pour contenir le dépôt (`isogeo_plugin` dans notre cas).

#### La branche

``` powershell
--branch qgis3
```

Indique que l'on veut cloner la branche "qgis3" du dépôt.

## Build

> TO DOC

## Deploy

> TO DOC
