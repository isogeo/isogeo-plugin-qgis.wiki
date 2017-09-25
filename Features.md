# Features

## Table of contents

<!-- toc -->

- [Search](#search)
  * [Semantic search](#semantic-search)
  * [Use contextual filters](#use-contextual-filters)
    + [Filter by keyword](#filter-by-keyword)
    + [Geographic filter](#geographic-filter)
    + [Filters](#filters)
- [Display and explore results](#display-and-explore-results)
  * [Order results](#order-results)
  * [Add data to the map canvas from the results](#add-data-to-the-map-canvas-from-the-results)
  * [Criteria](#criteria)
    + [Supported formats](#supported-formats)
      - [Vector files](#vector-files)
      - [Raster file](#raster-file)
      - [Spatial databases](#spatial-databases)
      - [Geographic webservices](#geographic-webservices)
    + [Other conditions](#other-conditions)
      - [Conditions to add a PostGIS table](#conditions-to-add-a-postgis-table)
      - [Conditions to add a file](#conditions-to-add-a-file)
      - [Conditions to add a geographic webservice](#conditions-to-add-a-geographic-webservice)
        * [Important information](#important-information)
  * [Display metadata](#display-metadata)
- [Advanced features](#advanced-features)
  * [Save quick searches](#save-quick-searches)
  * [Save default search](#save-default-search)
- [Settings](#settings)
  * [Change authentication keys](#change-authentication-keys)
  * [Get informations about share](#get-informations-about-share)

<!-- tocstop -->

_______


## Search

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/ui_tabs_main_search_empty_en.png|alt=Screenshot: UI with empty search]]

### Semantic search

The search bar is the first widget at the top left of the plugin window.

Metadata fields where terms are searched:: 
- title
- filename or table name
- abstract
- keywords
- INSPIRE themes

To know more about how does the Isogeo search engine works, [read the official online documentation](http://help.isogeo.com/en/features/inventory/search.html).

### Use contextual filters

#### Filter by keyword

To filter by keywords, check one or more in the dedicated drop-down list.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_options_keywords_en.png|alt=Screenshot]]

#### Geographic filter

To filter results on a geographical bounding box, pick a modality from the drop-down list.
It's possible to filter on:

- map canvas bounding box
- convex hull stored from an active layers

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_options_geographic_en.png|alt=Screenshot]]

By default, the geographical filter give all data which intersect with the bounding box selected. To change this behavior, choose a different operator in "Settings" tab, and then restart the search.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/settings_geographic_en.png|alt=Screenshot]]

#### Filters 

All others filters are operating the same way. The only exception is the filter on the available actions that need to be checked.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_options_actions_en.png|alt=Screenshot]]

Filters are contextualized: selecting one value update all drop-down lists.

___________

## Display and explore results

When a search is made (search terms or filter used), the number of results is updated and displayed in the orange button.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_show_en.png|alt=Screenshot]]

Clicking on this button displays search results in the table, 15 per 15 (pagination).

For each result, are displayed:

- the metadata title
- the last data update
- the geometry type
- available options to adda data to the map canvas (see below)

Two buttons allow navigation between different pages:

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_pagination_en.png|alt=Screenshot]]

### Order results

One displaye, results can be ordered.

By default, results are ordered according to a relevance rank. Obviously, when there is not text in the search bar, the relevance is the same for all results which are ordered by descending metadata creation date.

Others order options available:

- Alphabetical
- Metadata creation
- Metadata last update
- Data creation
- Data last update

### Add data to the map canvas from the results

To add a data directly to the map canvas, let's take a look to the options available in the "Add" column:

- The dataset can't be added: file is not reachable and any correct webservice is linked.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_addNot_en.png|alt=Screenshot]]

- The dataset can be added through only one way. The column "Add" is a button.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_addOk_one_en.png|alt=Screenshot]]

- The dataset can be added through different options. User choose its preferred option in the drop-down list.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_results_add_OK_multi_en.png|alt=Screenshot]]

### Criteria

#### Supported formats

##### Vector files

- DXF
- DGN
- Esri FileGDB
- Esri shapefile
- MapInfo tab

##### Raster file

- ECW
- Esri ascii grid
- Geotiff
- Intergraph gdb
- JPEG
- PNG
- XYZ

##### Spatial databases

- Tables PostGIS

##### Geographic webservices

- Web Feature Service (WFS)
- Web Map Service (WMS)
- Web Map Tile Service (WMTS)

#### Other conditions

##### Conditions to add a PostGIS table

A PostGIS table can be added if:

- the connection to the database has been already set in QGIS
- the option "Save username and passwaord" has been choosen
- the metadata has been created by the Isogeo Scan

##### Conditions to add a file

Metadata field "Resource location " has to contain the absolute path to the datafile.

This path must be reachable:
* by the systme user who launched QGIS (read);
* from the machine if the data is located on a local network.

##### Conditions to add a geographic webservice

Plugin supports webservices layers which have been associated to metadata.

Manual URLs to the service layer (deprectaed method) are supported too. See the online [recommendations on URLs syntax](http://help.isogeo.com/en/features/publish/webservices.html).

###### Important information

Be careful, if service layer title, description or style name contains any special characters, it won't be possible to display it. It's a QGIS issue and related to a bad encoding management in PyQGIS.

### Display metadata

For each search result, complete metadata can be displayed clicking on the title (first column):

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/ui_detailed_metadata_en_general.png|alt=Screenshot]]

__________

## Advanced features

### Save quick searches

Every search can be saved as a quicksearch in order to be useed as a shortcut and earn time in regular usage.

The process is simple:

- When search parameters are active (terms and/or filters), click on save button:

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_quicksearch_save_button_en.png|alt=Screenshot]]

- Name it in the popup:

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_quicksearch_save_popup_en.png|alt=Screenshot]]

- Pick the wanted quicksearch from the drop-down list:

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/search_quicksearch_pick_en.png|alt=Screenshot]]


### Save default search

In the "Settings" tab, user can configure the default search, i.e. the search parameters applied systematically when the plugin starts. By default, it's an empty search containing every metadata shared to the plugin application.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/settings_defaultSearch_en.png|alt=Screenshot]]

## Settings

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/ui_tabs_settings_en.png|alt=Screenshot]]

### Change authentication keys

It's also possible to change API authentication keys.

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/settings_switch_api_en.png|alt=Screenshot]]

### Get informations about share

[[https://github.com/isogeo/isogeo-plugin-qgis/blob/master/img/settings_shares_details_en.png|alt=Screenshot]]
