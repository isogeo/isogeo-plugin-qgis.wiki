# Install the Isogeo plugin for QGIS

There are different ways to install he plugin:

* standard users should use the stable channel for QGIS plugins;
* audacious users could use the experimental channel;
* experts can clone/download the repository or the last packaged version.

## Table of contents

<!-- toc -->

- [Standard process](#standard-process)
- [Use beta version](#use-beta-version)
- [Use last packaged version](#use-last-packaged-version)
- [Use development version](#use-development-version)

<!-- tocstop -->

_______


## Standard process ##

1. Request your application credentials filling [this form](http://www.isogeo.com/en/QGIS-Plugin/22);
2. Once you got the answer, create a share to the application *QGIS Plugin* in the administration console on [APP](https://app.isogeo.com/admin/shares);

    [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/app_share_toPlugin_en.png|alt=Screenshot: Create and configure a share]]

3. In QGIS, check network settings (proxy...) opening menu *Settings* > *Options...* ;

    [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/qgis_install_network_en.png|alt=Screenshot: Set network preferences]]

4. Install the plugin:
    
    [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/qgis_install_extension_en.png|alt=Screenshot: Install Isogeo plugin]]

5. Enter application ID and secret received by mail:

    [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/ui_auth_prompt_en.png|alt=Screenshot: Prompt dialog to enter your application credentials]]

Everything is ready!
Have good geo-searches!

## Use beta version ##

For audacious users:

1. In QGIS, launch plugins manager through menu *Plugins* > *Manage and install plugins...* ;
2. In *Settings* tab, enable experimental plugins:

  [[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/qgis_install_experimental_settings_en.png|alt=Screenshot: QGIS - Experimental extensions]]

3. It's also recomended to enable regular update checks.
4. Install and enable Isogeo plugin.

## Use last packaged version ##

For experimented users:

1. Download [last version](https://github.com/isogeo/isogeo-plugin-qgis/releases) ;
2. Uncompress within `C:\Users\%USERNAME%\.qgis2\python\plugins` on Windows or `/home/$USER/.qgis2/python/plugins` on Ubuntu ;

## Use development version ##

For developers:

Clone this repository within `C:\Users\%USERNAME%\.qgis2\python\plugins` on Windows or `/home/$USER/.qgis2/python/plugins` on Ubuntu, specifiying a foldername **without special character nor hyphen** (unlike the repository name...) :

```bash
cd C:\Users\%USERNAME%\.qgis2\python\plugins
git clone https://github.com/isogeo/isogeo-plugin-qgis.git isogeo_search_engine
```

It's also possible to clone the repository in any folder and add its path to the environment variable `QGIS_PLUGINPATH`.
