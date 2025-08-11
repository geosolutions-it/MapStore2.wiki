# Overview

The goal of this improvement is to create a new Widget, the "Selector", that acts as a centralized filter controller. This widget will allow users to filter the main map's layers and multiple other widgets (e.g., charts, tables, map(s) layers) from a single panel. The tool is aiming to provide a more intuitive and manageable user experience for creating complex, interactive dashboards and maps.

## Proposed By

- Lorenzo Natali

## Assigned to Release

TBD

## State

- [x] TBD
- [ ] Under Discussion
- [ ] In Progress
- [ ] Completed
- [ ] Rejected
- [ ] Deferred

## Motivation

The primary motivation stems from a specific user requirement for a unified filtering experience, where panel can control all dashboard components 
The current widget dependency system in MapStore, while powerful, presents some challenges:
* The dependency logic is defined on the dependent widget, making it difficult for users to configure and get a clear overview of all the connections from a single point.
* The system's complexity can be hard to manage, especially in advanced scenarios involving transitive dependencies or nested charts.

This proposal aims to introduce a more intuitive, centralized, and user-friendly approach to creating and managing these filter dependencies, improving the overall usability for the end-user.

## Proposal

We propose the creation of a new widget type, the "Selector". This widget will serve as a container for various filter controls (e.g., dropdowns, button groups, check/switches) and will manage the filtering logic for multiple targets, including other widgets and the main map layers.

### Mockup

#### General Idea

When try to create a widget from Dashboard or Map, a new entry "Selector" will be shown.


<img width="504" height="843" alt="image" src="https://github.com/user-attachments/assets/682c2d81-e823-4b1e-bec0-072938442f56" />

When the selector is selected, you will see a list, intially empty, where you can add many selectors.

The user can add controls from the "+" button. 

The "+" button will allow to select datasource of the control, control type and options (including layout options, mutual exclusion) and actions. 

At the end the list will show the preview of the list controls selected. This is the preview of the widget content. 

<img width="424" height="651" alt="image" src="https://github.com/user-attachments/assets/4a08b400-075e-466c-81b9-2312c7c6a3a9" />

The widget content will adapts and organize the content inside accrodingly, depending on the size. 

<img width="567" height="546" alt="image" src="https://github.com/user-attachments/assets/0a499c40-b4e8-4f1d-88cc-a28cd591118c" />

The adaptability option need to be designed. 

> [!Note]
> The current widget layout may not be optimal to show a list of many components. For this reason the user may need to create multiple widgets to adapt the UI. An alternative idea is to allow to render widgets in a new tab, in the TOC. 
> Anyway **this task is not part of this proposal**
> Here we report only a preview of the idea as a proof of concept. 
> 
> <img width="568" height="559" alt="image" src="https://github.com/user-attachments/assets/7fe06853-1fb2-4bdf-ac07-ddc273935bd6" />

#### Selector Configurer

The detailed mockup about this selector need to be designed. Anyway the general wizard will depend first on the control type.
When adding a new selector, the user can choose several types of selector. For now the 4 allowed types will be: 

- button bar
- drop down 
- checkbox
- radio

Future controls can be number or slider, that can have different wizards. But for these 4 types, we will have essentially the same workflow that consists in: 

- Control selection (type: button bar, dropdown...) 
- Data source ( static list of data, WFS )
- Control options (title, label attribute, single, multi-select)
- Actions (the operation to perform)

#### Control selection

Here it will be only the metter of selecting one of the 4 types available

##### Data source
Button bar, dropdown, options selector or radio will have all the same data source configuration. The datasource is generically an array of data. From this array of data, the user can later on select the values to use as label, filter etc...

For the moment we limit the datasource will allow only to "Insert a static JSON array". It will be a JSON editor, prefilled like this


```json
[{
   "label": "Label 1",
   "value": "Value1"
},
{ 
 "label" : "Label 2",
 "value" : "Value 2"
}]
```
- The user can fill any record of the array with the attributes needed, useful for the next steps. 
- The user **must** also indicate
   - an attribute to use as "Unique Identifier", to identify Uniquely the selection, preset to "value".
   - an attribute to use as "label", preset to "label" from the default
- More option may need to be defined later 

> [!note] 
> Future evolution may include the possibility to insert data from WFS. So the JSON input is only one option. With WFS, we may need also to 
> povide data source transformation rules (e.g. to derive attributes from existing attributes, transform numbers to strings and vice-versa...)

##### Control options

In this section, depending on the control and data selection, the user will be able to select if the tool can be: 
- Label (The heading of the control) 
- Icon
- Placeholder (to display when not selected)
- Presentation (e.g. for button bar inline/separated)
- Single/multi selection
- Other options to be defined (e.g. default select first/last, layout, show reset button, and future changes may include, depending on datasoruce pagination option/search for WFS)

##### Actions

The actions section is the more complex part of the widget. Here will be shown for each action type, the possible targets. Multiple actions can be performed at the same time by selecting at least one of the target for the action type. 
The actions selectable will be only: 
- "Filter": in this section will be listed
   - main map (if present)
      - list (WMS/WFS) layers.
   - map widgets (if present)
      - for each map widgets the maps inside
        - for each map list (WMS/WFS) layers.
   - chart widgets
      - for each chart, the traces, that corrispond to a list of (WMS/WFS) layers.
   - table widgets
      - for each table (it should be only 1), the list of WMS/WFS layers
- "Style":
   - main map (if present)
      - list (WMS) layers.
   - map widgets (if present)
      - for each map widgets the maps inside
          - list (WMS/WFS) layers

For each selected element, the UI will show the options to configure the proper action


###### Filter action

For the filter action, each item selected (from layers in items charts etc...) the user will need to select source field and target field. 
- Source field will be the attribute name of the data-source of the selector, and a dropdown will show the list of available attributes from datasource. The user can type it manually to force the attribute name.
- Target Field represents the attribute name of the layer. For this layer, a describe-feature-type will be done to load the fields. The user will be anyway able to edit the field name manually.

The filter will apply to the layer (additionally to the existing filters), when selecting the "value1" the filter here expressed in CQL, selecting as targetField `STATE_NAME` and as source field `value`.

```sql
"STATE_NAME" = 'value1'
```

> [!note]
> These kind of filters can be applied to layers by combining the `filters` array inside the filter object, and referenced by a unique "ID" to recognize them and replace them accodringly. See [mapstore Format](https://docs.mapstore.geosolutionsgroup.com/en/latest/developer-guide/LayerFilter/#mapstore-format)

> [!note]
> Future expansion can allow to
> - insert a template for the filter as CQL (to use filter like `<` `>` `ilike`)
> - include spatial operators (when geometries are inputs, e.g. when WFS source is available).

###### Style action

The style action will allow to change the style of the layer based on the selection of the category. In this case, the style name must be a field of the data source.

##### Future actions

Future action may include: 
 - pan
 - zoom 
 - visibility (turn on/off layers when selected/unselected)


### Technical Solution 

#### Technical Limitations

The current inter-widget connection system in MapStore relies on a `dependenciesMap` object within each dependent widget's configuration. This object maps properties of the widget (e.g., filter, layers) to specific data paths in the application state, which often point to a controlling widget.

An example of the current dependency structure is:

```json
{
  "dependenciesMap": {
    "viewport": "widgets[...].maps[...].viewport",
    "layers": "widgets[...].maps[...].layers",
    "filter": "widgets[...].filter",
    "quickFilters": "widgets[...].quickFilters",
    "layer": "widgets[...].layer",
    "options": "widgets[...].options",
    "mapSync": "widgets[...].mapSync",
    "dependenciesMap": "widgets[...].dependenciesMap"
  }
}
```

`dependenciesMap` is translated by `depedenciesToWidget` enhancer to the effective values, passed with `dependencies` attribute (except `dependenciesMap` entry that is evaluated to override the keys with transitive dependencies from other widgets. 
E.g. if "filter" is defined in `dependenciesMap.dependenciesMap` the value will be taken evaluating the last `dependenciesMap` object, recursively. 

So the final dependencies object is this. 

```json
{
  "dependencies": {
    "viewport": [1,2,3,4],
    "layers": [{"id":...}, {"id": ...}],
    "filter": [...},
    "quickFilters": [...],
    "layer": {...},
    "options": {...}
  }
}
```

This stuctured aimed to provide the functionalities of transitive connection and to manage the parent-table system anyway this system is hard to understand, manage and maintain. 
The solution proposed tries to live aside from it and to guarantee backward compatibility. Anyway, when the new tool is implemented, we may decide to review the current dependency system. 

### New Internal dada structure: "Selector" Widget Structure

The "Selector" widget will have a configuration that defines its controls and the actions they trigger.

```json
{
    "id": "f1a9b2c0-2d3e-11ef-a1b2-c3d4e5f6g7h8",
    "widgetType": "selectorHub",
    "title": "Dashboard Controller",
    "dataGrid": {
        ...
    },
    "controls": [
        {
            "id": "123456678",
            "type": "combobox",
            "label": "Filter by Sub-Region",
            "icon": "...",
            "data": {...}, // list of options, from layer...
            "labelAttribute": "STATE_NAME",
            "multi": true
        },
        {
            "id": "p7896523457676",
            "type": "button-group",
            "icon": "...",
            "label": "Filter by Female Population Ratio",
            "multi": false,
            "data": {
               "type": "local", 
               "options" [
	                { "label": "All", "value": null },
	                { "label": "Female < 49%", "value": "P_FEMALE < 49" },
	                { "label": "Female > 51%", "value": "P_FEMALE > 51" }
	            ]
            },
            "labelAttribute": "label",
            "actions": [
					{
						"type": "widget",
						"target": "map.layers['<layer-id>']",
						"outputId": "e13df4c0-53c8-11ea-bc50-9931c4e30b1f",
						"actionType": "filter",
                                                "options": {"...": "define options for the actionType",
						"value": "{controls.population_ratio_buttons.value}"
					}
			],
        },
        "actions":  [
				{
					"type": "filter",
					"target": "widgets[...].charts[...]",
					"targetAttribute": "SUB_REGION",
					"value": "{controls.sub_region_selector.value}"
				},
				{
					"type": "filter",
					"target": "map.layers['<layer-id>']",
					"attribute": "SUB_REGION",
					"value": "{controls.sub_region_selector.value}"
				}
			]
		}
    ],
     "output": {
	    "86009090-53c8-11ea-bc50-9931c4e30b1f": { "filter": ... },
	    "e13df4c0-53c8-11ea-bc50-111111111111": { "filter": ... },
	    "53c8-53c8-53c811ea-bc50-9931c4e30b1f": { "filter": ... }
     }    
}
```

- `controls`: lists the interactive tools. Now `dropdowns` and `button-group`. Future can be checkboxes etc...
	- `type`: is the type of the control.
	- `data` represent the data source for the control. Depends on the control. for `dropdowns` can make sense to have a list of presets, or WFS data as source.
- `actions`:  each control can have some actions to perform. These actions can have:
		- `type`: `filter`, (future zoom, center...). Depending on the target, the configurer will prompt different possible targets, and the configuration of the action. Note: filter generation can have multiple strategy (from cql_template replacing from data attributes, to complex UI)
		- `targetID`: an id where to put in output the result of the action. It will be in fact a change of 
		- ... other options depending on the filter, TBD. 
- `output`: each action will produce here a result, that will be dependencies to pull

### New Dependency Key: `controlledBy`

To connect other widgets to the "Selector", we will introduce a new dependency key: `controlledBy`. A dependent widget's `dependenciesMap` will look like this:

```json
{
    "dependenciesMap": {
      "controlledBy": "widgets['<selector-hub-id>'].output['<some-output-id>']"
    }
}
```

where: 
- the `'selector-hub-id'` represents the ID of the ControllerHub widget
- `some-output-id` represent a specific key of the `output` object. The object pointed by this key will contain the effective properties to pass to the widget. 

```
 "output": {
	    "86009090-53c8-11ea-bc50-9931c4e30b1f": { "filter": ... },
	    "e13df4c0-53c8-11ea-bc50-111111111111": { "filter": ... },
	    "53c8-53c8-53c811ea-bc50-9931c4e30b1f": { "filter": ... }
     } 
```


In fact `controlledBy` will work in a similar way of `dependenciesMap`, by injecting properties. But instead of `dependenciesMap`, it will take the values directly form the `output` value stored of the widget state. The output value in widget controller will be generated accordingly to the action system configured.

so the final `filter` attribute of the widget will come from `widget.output[<id>].filter` of the other widget

> [!NOTE]
> we can decide to pass new  variables  (not only filters and layers ) or enhance the existing system by allowing combination of data.

This approach centralizes the filtering logic in the "Selector" and makes the connection on the dependent widget a simple, single-line pointer.

The `buildDependencies` function will be updated to handle this new key, retrieving the payload (e.g., { "filter": "..." }) from the "Selector"'s output and spreading it into the dependent widget's props.

### Filtering Map Layers

Actions can target layer IDs directly (e.g., `"target": "map.layers['...']"`). A dedicated epic will listen for these actions and apply the corresponding filters to the map layers.


