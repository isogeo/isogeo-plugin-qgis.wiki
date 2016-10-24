# Installer le plugin QGIS en version de développement

Toujours en phase de développement active, il est possible d'installer le plugin de deux façons différentes :

* pour les utilisateurs standards, via le canal expérimental du gestionnaire d'extensions intégré à QGIS ;
* pour les utilisateurs avancés, via le téléchargement du dépôt.

### Procédure ###

1. Demander la création de votre application en envoyant un mail à [projets+qgis@isogeo.fr](mailto:projets+qgis@isogeo.fr?subject=[Plugin QGIS] Demande d'accès) en indiquant quel(s)) groupe(s) de travail est/sont concerné(s) ;

2. Une fois la réponse reçue, créer un partage vers l'application *Plugin QGIS* dans l'administration des partages sur [APP](https://app.isogeo.com) ;

    [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/app_share_toPlugin.png|alt=Screenshot: Create and configure a share]]

3. Dans QGIS, vérifier les paramètres réseau (proxy...) via le menu *Préférences* > *Options...* ;

    [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/qgis_install_network.png|alt=Screenshot: Set network preferences]]

4. Installer le plugin :
    
    [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/qgis_install_extension.png|alt=Screenshot: Install Isogeo plugin]]

5. Entrer les identifiants reçus par mail au premier lancement du plugin :

    [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/ui_auth_prompt.png|alt=Screenshot: Prompt dialog to enter your application credentials]]

Voilà c'est fait !
Bonnes recherches :)

### Utiliser la version bêta

    1. Dans QGIS, ouvrir le Gestionnaire d'extensions : menu *Extension* > *Installer/Gérer les extensions...* ;
    2. Dans *Paramètres*, activer les extensions expérimentales :

        [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/qgis_install_experimental_settings.png|alt=Screenshot: QGIS - Experimental extensions]]

    3. Il est aussi recommandé d'activer les mises à jour à chaque démarrage ou au moins hebdomadaires.
    4. Activer l'extension via le gestionnaire de plugins de QGIS.

### Utiliser la dernière version packagée

Méthode pour les utilisateurs expérimentés :

    1. Télécharger la [dernière version du plugin](https://github.com/isogeo/isogeo-plugin-qgis/releases) ;
    2. Décompresser dans `C:\Users\%USERNAME%\.qgis2\python\plugins` pour Windows ou `/home/$USER/.qgis2/python/plugins` pour Ubuntu ;

### Utiliser la version en développement

Méthode pour les utilisateurs avancés :

    1. Télécharger la [dernière version du plugin](https://github.com/isogeo/isogeo-plugin-qgis/archive/master.zip) ou cloner le dépôt ;
    2. Décompresser dans `C:\Users\%USERNAME%\.qgis2\python\plugins` pour Windows ou `/home/$USER/.qgis2/python/plugins` pour Ubuntu ;
