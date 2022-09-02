# Overview
This proposal aims to review the current implementation of [MS query parameters](https://mapstore.readthedocs.io/en/latest/developer-guide/map-query-parameters/) handling for easier use for not advanced users.

## Proposed By

- Tobia Di Pisa

## Assigned to Release

The proposal is for 2022.02.01

## State
- [X] Under Discussion
- [ ] Accepted
- [ ] In Progress
- [ ] Completed
- [ ] Rejected
- [ ] Deferred

## Proposal

The goal is to leverage the current actions system in order to reduce the impact on the existing code base as well as to introduce a simplified mode for managing query parameters through GET requests. Therefore, the current implementation as currently described in [`online documentation`](https://mapstore.readthedocs.io/en/latest/developer-guide/map-query-parameters/) will remain available anyway.

The final result will allow to use a simplified set of query parameters for the purpose. 

What are existing parameters that don't need to be considered for this enhancement because they are already simple to use:

- Center
- Zoom
- Marker
- Bbox

What are parameters that need to be taken into account for this task instead:

- featureInfo

Some existing actions that are effectively relevant for this work:

- Map Info (SEARCH:SEARCH_WITH_FILTER)
- Add Layers (CATALOG:ADD_LAYERS_FROM_CATALOGS)

New parameter to be added:

- background: to allow to add a map background to the map and activate it

### featureInfo

In the simplified mode it will be possible to specify only the coordinates to be used for the Identify request. 

**Example:**

`#/viewer/openlayers/{map_id}?featureinfo={lat},{lon}`

### Map Info

A new set of query parameters will be introduced for this. At loading time of the viewer MapStore will be able to converts those parameters in the corresponding action (_SEARCH:SEARCH_WITH_FILTER_) and execute it.

**Example:**

It will be possible to run this action:

`{`
    `"type": "SEARCH:SEARCH_WITH_FILTER",`
    `"cql_filter": "ID=75",`
    `"layer": "WORKSPACE:LAYER_NAME"`
`}`
 
using simple query parameters like:

`#/viewer/openlayers/{map_id}?mapInfo=WORKSPACE:LAYER_NAME&mapInfoFilter='ID=75'`

### Add Layers

Using the same logic as before a new set of query parameters will be introduced for this too. At loading time of the viewer MapStore will be able to converts those parameters in the corresponding action (_CATALOG:ADD_LAYERS_FROM_CATALOGS_) and execute it.

**Example:**

It will be possible to run this action:

`{`
    `"type": "CATALOG:ADD_LAYERS_FROM_CATALOGS",`
    `"layers": ["workspace1:layer1", "workspace2:layer2", "workspace3:layer3"],`
    `"sources": ["catalog1", "catalog2", {"type":"WMS","url":"https://example.com/wms"}],`
    `"options": [{"params":{"CQL_FILTER":"NAME1='value1'"}}, {"params":{"CQL_FILTER":"NAME2='value2'"}}, {"params":{"CQL_FILTER":"NAME3='value3'"}}]`
`}`
 
using simple query parameters like:

`#/viewer/openlayers/{map_id}?addLayers=workspace1:layer1,workspace2:layer2,workspace3:layer3&layerFilters="NAME1='value1'","NAME2='value2'","NAME3='value3'"`

The logic will be the same, therefore the layers present in the **addLayers** list will be added to the existing map as usual and CQL filters present in the **layerFilters** list will be applied to the corresponding layers respecting the same sequence of the **addLayers** list. Therefore:

- workspace1:layer1 -> NAME1='value1'
- workspace2:layer2 -> NAME2='value2'
- workspace3:layer3 -> NAME3='value3'

This simplified method has the only limitation that it is not possible to add layers from different sources. A default source will be used instead in this case. That default source (with one of the same supported source types of the corresponding action) will be defined through a new dedicated configuration property in _localConfig_ instead of using the default of the catalog tool. That new dedicated property can be configured with a complete source configuration as well as with only the ID of one of the sources listed for the catalog tool in _localConfig_. This choice wants to ensure that:

- The same source will be used for all viewers (maps, contexts)
- One of the supported source type is used: WMS, WMTS and WFS 

It will be always possible to concatenate query parameters as usual, like:

`#/viewer/openlayers/{map_id}?addLayers=workspace1:layer1&layerFilters="NAME1='value1'"&mapInfo=workspace1:layer1&mapInfoFilter='ID=75'`

or, for example:

`#/viewer/openlayers/{map_id}?addLayers=topp:states&actions=[{"type":"SEARCH:SEARCH_WITH_FILTER","cql_filter":"STATE_FIPS=34","layer":"topp:states"}`

### background

There is anyway the need to have a query parameter to be able to specify the desired background layer in the URL. 
The new parameter will allow to specify the layer name to be loaded from the configured default source (as specified above) if its type is one of the supported for background layers: WMS or WMTS. Otherwise the parameter will be ignored.

**Example:**

`#/viewer/openlayers/{map_id}?background=workspace:layer`

If that parameter is speficified as a query parameter in the URL the background layer will be added and activated in the Background Selector.
 