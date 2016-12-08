# Installer le plugin QGIS

Il est possible d'installer le plugin de plusieurs façons différentes :

* pour les utilisateurs standards, via le canal stable du gestionnaire d'extensions intégré à QGIS ;
* pour les aventuriers, via le canal expérimental du gestionnaire d'extensions intégré à QGIS ;
* pour les experts, via le téléchargement du dépôt dans le dossier des plugins de QGIS.

## Table des matières

<!-- toc -->

- [Procédure standard](#proc%C3%A9dure-standard)
- [Utiliser la version bêta](#utiliser-la-version-b%C3%AAta)
- [Utiliser la dernière version packagée](#utiliser-la-derni%C3%A8re-version-packag%C3%A9e)
- [Utiliser la version en développement](#utiliser-la-version-en-d%C3%A9veloppement)

<!-- tocstop -->

_______

## Procédure standard ##

1. Demander l'accès en remplissant [ce formulaire](http://www.isogeo.com/fr/Plugin-QGIS/22) ;

2. Une fois la réponse reçue, créer un partage avec un ou plusieurs catalogues vers l'application *Plugin QGIS* dans l'administration des partages sur [APP](https://app.isogeo.com) ;

    [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/app_share_toPlugin_fr.png|alt=Screenshot: Create and configure a share]]

3. Dans QGIS, vérifier les paramètres réseau (proxy...) via le menu *Préférences* > *Options...* ;

    [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/qgis_install_network_fr.png|alt=Screenshot: Set network preferences]]

4. Installer le plugin :
    
    [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/qgis_install_extension_fr.png|alt=Screenshot: Install Isogeo plugin]]

5. Entrer les identifiants reçus par mail au premier lancement du plugin :

    [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/ui_auth_prompt_fr.png|alt=Screenshot: Prompt dialog to enter your application credentials]]

Voilà c'est fait !
Bonnes recherches :)

## Utiliser la version bêta ##

Pour les aventuriers :

1. Dans QGIS, ouvrir le Gestionnaire d'extensions : menu *Extension* > *Installer/Gérer les extensions...* ;
2. Dans *Paramètres*, activer les extensions expérimentales :

  [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/qgis_install_experimental_settings_fr.png|alt=Screenshot: QGIS - Experimental extensions]]

3. Il est aussi recommandé d'activer les mises à jour à chaque démarrage ou au moins hebdomadaires.
4. Activer l'extension via le gestionnaire de plugins de QGIS.

## Utiliser la dernière version packagée ##

Méthode pour les utilisateurs expérimentés :

1. Télécharger la [dernière version du plugin](https://github.com/isogeo/isogeo-plugin-qgis/releases) ;
2. Décompresser dans `C:\Users\%USERNAME%\.qgis2\python\plugins` pour Windows ou `/home/$USER/.qgis2/python/plugins` pour Ubuntu ;

## Utiliser la version en développement ##

Méthode pour les développeurs :

Cloner le dépôt dans `C:\Users\%USERNAME%\.qgis2\python\plugins` pour Windows ou `/home/$USER/.qgis2/python/plugins` pour Ubuntu, en spécifiant un nom de dossier **sans caractères spéciaux ni tiret** (contrairement au nom du dépôt) :

```bash
cd C:\Users\%USERNAME%\.qgis2\python\plugins
git clone https://github.com/isogeo/isogeo-plugin-qgis.git isogeo_search_engine
```

Il est aussi possible de cloner le dépôt dans n'importe quel dossier et d'ajouter son chemin à la variable d'environnement `QGIS_PLUGINPATH`.
