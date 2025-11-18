# Overview

The goal of this improvement is to allow MapStore dashboards and widgets to be extendible and connectable at a higher level than the actual one. The current dependency model relies on fragile, low-level attribute path declarations, limiting bidirectional communication and flexibility. The new system introduces a standardized Event Bus and a Hierarchical Metadata Structure to enable easy, stable, and highly granular coupling of interactive elements (Layers, Traces, Quick Filters).

## Proposed By

- Lorenzo Natali

## Assigned to Release

The proposal is for 2026.01.00

## State

- [x] TBD
- [ ] Under Discussion
- [ ] In Progress
- [ ] Completed
- [ ] Rejected
- [ ] Deferred

## Motivation

The existing dependency model (`dependenciesMap: { "target_attr": "widgets[source_id].source_attr" }` ) presents significant limitations:
- Fragility and Tight Coupling: Dependencies rely on hardcoded paths to widget internal attributes, breaking if the widget's internal state structure changes.
- Lack of Granularity: It is difficult to target specific internal elements (e.g., a single trace or a specific layer) without exposing complex component internals.No Native Bidirectional Flow: Handling loops and defining two-way communication (e.g., Map selects $\leftrightarrow$ Table filters) is complicated and error-prone.
- Poor UI/UX: The configuration UI cannot intuitively display connection options because widget roles are not standardized or public.

This proposal aims to replace the Pull Model (Target pulls data) with a robust, pluggable event push Model (source pushes actions).

# Tecnical Background

The new architecture leverages the existing Redux Store as the event bus. The core innovation is the introduction of a central Wiring Map managed by a Redux Middleware, which decouples the emitters from the receivers.

Core Architectural Components
1. Event Bus (Redux): The central channel for standardized actions (WIDGET_ACTION).
2. Wiring Map: A flat list of directional arcs (Source $\to$ Target) defining active connections.
3. Routing Middleware: The logic component that intercepts WIDGET_ACTION and uses the Wiring Map to dispatch targeted WIDGET_UPDATE actions.

# Proposal

## Definitions

| **Term**               | **Description**                                                                                                                                                                                        |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Widget Metadata**    | The hierarchical JSON structure describing all standard interaction points (`actions`, `acceptableAttributes`) of a widget and its nested elements (e.g., `map_object`, `layer_object`).               |
| **Node Path**         | The unique, composite, and logical identifier (e.g., `widget[ID].maps[ID]layers[ID].viewport`) used for routing, generated from the Metadata hierarchy.                                         |
| **Action Emitted**     | A standardized command triggered by a widget (e.g., `onDataSelect`). This is a public contract.                                                                                                        |
| **Target Attribute**   | The standardized dependency property the widget is prepared to receive (e.g., `filter`, `viewport`).                                                                                                   |
| **Filter Composition** | The internal mechanism within a target element (Layer, Trace) to combine static filters, local filters, and external filters (received via `dependencies.filters`) using an **AND logical** operation. |


## Design

The design is centered on the following processes: 
1. Configuration
2. Metadata 
3. Backward compatibility

The general architecture is dual:
- A tree, that represents our GUI components, with elements directly descendent (widgets --> mapWidget --> map_1--> layer_1, widgets --> chartWidget --> chart_1 --> trace_1, map, map --> layers --> layer_1 ). 
- The connectable elements of this tree can contain some metadata regarding possible connections
- A graph represents the ineractions between the elements.


### 1. Configuration

The first enhance that we need to do in order to make the system more flexible and manageble is to transform the logic from pull into push.
In odrder to properly manage the communication between a set of nodes, we need to create a graph structure rather then a tree structure.
This allows items to be connected with a matrix straegy, and use graph theory algorithm to manage the items and the connections.




### 2. Component Structure and Hierarchy

The interaction points are organized in a navigable tree to support complex nesting (e.g., Charts inside a Widget, Traces inside a Chart). Non-interactive structural nodes (collection) are used for grouping.
This tree structure can be generated by a function that receives the current widgets configuration (and information about other plugin that can interact, e.g. map plugin). 

This tree, properly filtered, can be used to propose the UI to the user for selecting the proper targets for actions.


```mermaid
flowchart TD

flowchart TD

    %% ROOT
    ROOT["root (element)"]

    %% MAP CASE
    ROOT --> MAP["map (element)"]
    MAP --> MAP_LAYERS["layers (collection)"]

    MAP_LAYERS --> L1["layer-1 (element)"]
    MAP_LAYERS --> L2["layer-2 (element)"]

    %% WIDGETS COLLECTION
    ROOT --> WCOLL["widgets (collection)"]

    %% WIDGET EXAMPLE
    WCOLL --> W1["widgets['w-id-1'] (element) chart widget"]
    WCOLL --> W2["widgets['w-id-2'] (element) map widget"]
    WCOLL --> W3["widgets['w-id-3'] (element) table widget"]
    WCOLL --> W4["widgets['w-id-4'] (element) counter widget"]
    WCOLL --> W5["widgets['w-id-5'] (element) legend widget"]

    %% CHARTS INSIDE WIDGET
    W1 --> CHCOLL["charts (collection)"]
    CHCOLL --> CH1["chart[id=chart-id-1] (element)"]

    %% TRACES INSIDE CHART
    CH1 --> TRCOLL["traces (collection)"]
    TRCOLL --> TR1["trace[id=trace-id-1] (element)"]

    %% MAPS INSIDE WIDGET
    W2 --> WMAPCOLL["maps (collection)"]
    WMAPCOLL --> WMAP1["map[id=map-1-id] (element)"]

    %% MAP LAYERS INSIDE WIDGET MAP
    WMAP1 --> WLAYER_COLL["layers (collection)"]
    WLAYER_COLL --> WLAYER1["layer[id=layer-id-1] (element)"]

    %% Table Widget
    W3 --> WTABLE["tables (collection)"]

```

> [!note]
> this stucture of metadata is not saved anywere, but generated on the fly, from a node, to easely:
> - find events emitted by a widget/tool.
> - generate UI for wiring selection
> - filter by `expectedDataType` possible targets (and exclude invalid targets).

#### General tree structure and definitions

Every node of the tree can be of 2 types:

- `element`: is the effective interactive unit. IT can be identified by `name` or `id`. Represent typically an object.
- `collection`: is a group of nodes. Have children only with `id`. Represents typically an array.

The **path** to each node is identified by `name` or `id`. They can not be both present.

With this abstraction we want to represent:
- `widgets` is a collection, containing all the widgets identifieable by `id`. 
- `widgets['w-id-1'] is an element
- `widgets['w-id-1'].charts is a collection.
- `widgets['w-id-1'].charts['chart-id-1'] is an element
- `widgets['w-id-1'].charts['chart-id-1'].traces is a collection
- `widgets['w-id-1'].charts['chart-id-1'].traces['trace-id'] is an element
- `widgets['w-id-1'].maps is a collaction
- `widgets['w-id-1'].maps['map-id-1'] is an element
- `widgets['w-id-1'].maps['map-id-1'].layers is a collection
- `map` is an element (only in case of widgets on map).
- `map.layers`: is a collection, containing several elements: `map.layers['layer-1']`, `map.layers['layer-2'].

##### node elements

- `id`: is the identifier of an element in a collection
- `name` is the identifier of an element or a collection in an element
- `title`: title to describe the element ( to be localized ).
- `icon`: optional icon to show in UI. can have the prefix `ms-` for mapstore icon, `fa-` for font-awsome icons.
- `children`: an array of element that belong to the element.
- `interactionMetadata` only element can have them. Define the contract in terms of `emitters` and `targets`.
    - `emitters`: an array of entries that have:
      - `eventType` an event that triggers the event.
      - `dataType` the data type emitted.
      - `eventProperties`: some specific event properties, to be used as additional utility for data matching (e.g. layer, attributeName ...).
    - `targets`: an array of have that have:
        - `expectedDataType`: The `dataType` expected.
        - `targetProperty` the attribute where to "write" the received data.
        - `mode` (update, upsert).

This model allows, given the widget i'm implementing, to
- easely identify the events emitted (by `dataType`) of a widget. In case of new widget we suggest to have a function that extract this data recursively from a generic node.
- The events that can be received (matching with `expectedDataType`). Properly filtering the tree, we can create the tree of possible targets in the UI.

##### Examples:

map widget:

```json
{
    "type": "element",
    "title": "Map 1",
    "id": "id-map-widget-1",
    "children": [{
       "type": "collection",
       "name": "maps",
       "children": [{
          "id": "map-1-id",
          "type": "element",
          "interactionMetadata": {
            "emitters": [
              { "eventType": "viewportChange", "dataType": "BBOX_COORDINATES" }
            ],
            "targets": [
              { 
                "targetProperty": "viewport",
                "expectedDataType": "BBOX_COORDINATES",
                "mode": "update" 
              }
            ]
          },
         "children": [{
            "type": "collection",
            "name": "layers",
            "children": [{
               "id": "layer-id-1", 
               "interactionMetadata": {
                    "emitters": [
                    ],
                    "targets": [
                      { 
                        "targetProperty": "filter",
                        "expectedDataType": "MAPSTORE_FILTER",
                        "mode": "upsert",
                        "targetKey": "layerFilter.filters" 
                       }
                    ]
                  }
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```
     

##### Root node 

The root node can be used as an initial container for valid communication targets. It has the advantages to:
- allow to implement both the cases that we have only widgets (dashboard), where we have also the standard map (map with witdgets) and future expansions (e.g. timeline, feature info...).
- It's easy to generate the path using this tree, with a recursive algorithm, removing `root.` from the beginning of the path.

Here in the case of dashboard

```json
{
   "type": "element",
   "name": "root",
   "children": [{
        "type": "collection",
        "name": "widgets",
        "children": [] 
    }]
}
```

Here the root in case of map

```json
{
   "type": "element",
   "name": "root",
   "children": [{ 
        "type": "element",
        "name": "map",
        "interactionMetadata": {
            "emitters": [
              { "eventType": "viewportChange", "dataType": "BBOX_COORDINATES" }
            ],
            "targets": [
              { 
                "attributeName": "viewport",
                "expectedDataType": "BBOX_COORDINATES",
                "mode": "update" 
              }
            ]
          },
        "children": [{
          "type": "collection",
          "name": "layers",
          "children": []
        }]
   }, {
        "type": "collection",
        "name": "widgets",
        "children": [] 
    }]
}
```

#### List of emitters, targets, transformers






