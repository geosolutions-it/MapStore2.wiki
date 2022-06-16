# Overview

The goal of this improvement is to allow MapStore runtime load of plugins and their side-effects, to reduce the size of the initial JS downloaded and to allow to create extensions that do not affect the other pages.

## Proposed By

- Lorenzo Natali

## Assigned to Release

The proposal is for 2022.02.00 (first version integrated with GeOrchestra). 

## State

- [x] TBD
- [ ] Under Discussion
- [ ] In Progress
- [ ] Completed
- [ ] Rejected
- [ ] Deferred

## Motivation

The improvement is proposed to make MapStore initial load faster, and allow sandboxing of plugins in the same time, by loading epics/reducers in a second time. 

# Tecnical Background

Actually MapStore provides some partial implementations for dynamic load of plugins: 

- **loadPlugin/enabler**: Defined as *lazy plugins* allows to load only the component of plugins. It is actually used by: `Print`, `MapImport`, `ThematicLayer`. It can be replaced by [React.lazy](https://reactjs.org/docs/code-splitting.html#reactlazy) + a `connect` for the enabler. So we may decide to **deprecate** this to clean up the code.
- Extensions: allows to load a plugin for a module. Implemented by `withExtensions` enhancer applied to the `StandardApp` allows to import plugins definition, but these are loaded only at the beginning. 

The new feature should allow to: 

- [ ] Load the code only when effectively required (e.g. when plugin is rendered)
- [ ] Allow the extensions to do it too.

After a first investigation and a implmentation attempt, we had a sync with dev team.

We noticed that @allyoucanmap already developed a similar work for GeoNode, that looks a lot similar to first attempt, so to illustrate the main concept we can refer to it: 

Here the `plugins.js` file imports dynamically the files: 

https://github.com/GeoNode/geonode-mapstore-client/blob/master/geonode_mapstore_client/client/js/plugins/index.js

an hook here:

https://github.com/GeoNode/geonode-mapstore-client/blob/master/geonode_mapstore_client/client/js/hooks/useLazyPlugins.js

is used in the page to load pending plugins:

https://github.com/GeoNode/geonode-mapstore-client/blob/master/geonode_mapstore_client/client/js/routes/Viewer.jsx#L76-L79

The difference between this solution and the one we want to apply to the main project are: 

- The plugins in this case are loaded in page context. For the main project we should instead load plugins once for all, incrementally on needing
- A nice to have is to create several modules, reusing and powering the extensions system, in order to make MapStore more modular. 
- We need also to isolate the side effect as much as possible

# Proposal

## Definitions

### MapStore Loader Component

A **MapStore Loader Component** is a **React Component** that uses a specific API, called **module API**, provided by MapStore, to:

- Register Plugins, epics, reducers
- Optionally unregister epics, reducers **see section about unregister**
- Call an API callback to notify finalization. 

On component mount, it can : 

- load implementation

On implementation load it can: 

- Register reducers and epics to the store
- Define/ReDefine plugins implementations (maybe using with loadPlugin). 

On component unmount, the module can **optionally**
- Unregister epics and reducers
- Unload plugin definition if it is not necessary.

## Design

The general idea is to delegate to a MapStore Module Component the possibility to dynamically load implementation of plugins and so register reducers, epics and even **plugins definitions** on the fly. 

### Plugins

Some utility function will allow to transform a plugin into a module with proper options to override some or all their parts.
The module will remain a plugin, with the difference that on implementation load it can re-define it's own implementation by registering a plugin with the same name. 

In particular a plugin that is a module, can override even it's own definition on the fly, finalizing the load of the implementation. 

**This is the most delicate part of this proposal and so we should verify it with a proof of concept before to proceed with the rest of the implemnentation**

### Flexibility of modular design 

This design allows to modularize MapStore in multiple ways. 

Here some ideas: 
- A module can load multiple plugins at once. So we can organize code of interoperating plugins in a single modules. 
- Even a Page can register plugins/epics/reducers instead of the plugin itself. So pages that require some specific plugins may take care of loading them, instad of delegating the plugin to lazy load everything.

For the moment we will try to limit the loading of Modules only by plugin theirself. With this design, we can in the future 

## Suggested Implementation.

### Store support

The store is already provided in the react context. The idea is to add to the store the possibility to add/remove reducers and epics with a **store manager** like [this](https://redux.js.org/usage/code-splitting#using-a-reducer-manager). 
The manager should have additional functions to register/unregister epics, in the way that actual `augmentStore` does on startup (note the usage of `rootEpic.next(epic)` that doesn't stop the current epics running) with the possibility to unregister the epic too, by name. 

Finally we should change the implementation of `augmentStore` to use the new  methods from `storeManager` Api. 

### Module support

The module support is provided at `StandardApp` level, with an enhancer called `withModuleSupport`. 

The enhancer, applied **after** the `withExtensions` enhancer, will add the following functionalities:

- Override `pluginsDef` property in a similar way of `withExtensions` registering plugins loaded dynamically. 
- Adding a `moduleAPI` object to the react context.

the `MapStoreModuleAPI` is an object with the following properties: 

- `registerPlugins`: the function can be called to register a new plugin definition
- `storeManager` optional reference to storeManager of the store.

The enhancer will be similar to `withExtension`, and it will apply to `pluginsDef` an override/add definition for some plugins. 

## About unregister epics / reducer

This is not properly a requirement, but more an idea that comes from the original needing of sandboxing some extensions, not well written, that may affect the rest of the application.
 
Anyway this may become very hard to manage. We may suggest instead some guidelines for writing plugins. Dynamic loading of the code when effectively used is already an improvement in that way. 

# Suggested Tasks

- Optional:
   - [ ] Deprecate `loadPlugin/enabler` in favor of `React.lazy`
   - [ ] Replace actual implememtations of `loadPlugin/enabler` for MapImport/Print/ThematicLayer


[TBD]

