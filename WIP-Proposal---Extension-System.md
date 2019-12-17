## Overview
he aim of this improvement is to make possible to upload and add extensions to MapStore. 

### Proposed By

- Lorenzo Natali

### Assigned to Release

The proposal is for 2020.02.00 (first version integrated with GeOrchestra).

### State
- [x] Under Discussion
- [ ] In Progress
- [ ] Completed
- [ ] Rejected
- [ ] Deferred

### Motivation

The improvement is proposed to support the integration with GeOrchestra and to make MapStore more extensible without need to created custom projects

### Proposal

We have already in development the context editor that allow to create some mapviewer contexts with a subset of the existing plugins. With this extension we want to allow: 

- Administrators to upload extensions (contaning 1 or more plugins, extensible in the future with other possibilities, for instance pages...)
- For extensions uploaded and activated, they can be selected from the context editor and so added to a map context

Extension should so include **1 or more plugins**, some **metadata**, **localization files** and they should be extensible in the future. 

In order to provide this kind of extension system to MapStore we have to provide at least the following functionalities: 

- Support to load javascript bundles not compiled with MapStore
- Support on front-end and back-end to handle new extensions (install, uninstall, end-points to provide extensions to load, metadata and translation files for them
- Support in context editor to browse existing plugins together with plugins from extensions

### Support load javascript bundles not compiled in MapStore

There is a draft PR about this here: 

**TBD** @mbarto please provide some details about this solution

### Support on back-end to handle new extensions

For this support we need: 

- UI and Back-End for upload, activation, installation, un-installation
- Support to load plugins code and localization files from extensions transparent to MapStore. 

#### UI/Back-end for upload

##### Format of the extension package

The proposed extension package is a zip file containing the following data: 
- `index.json`: a json containing the metadata of the plugin
- `translations` a folder with the additional i18n json files, following the same naming convention in mapstore. `data.<en_EN>.json`
- `index.js`: The javascript bundle to load

**TBD** UI and interactions to upload extensions

#### Support to load extensions

The proposal consists to modify the load system of MapStore adding a `plugins.json` loading system, containing the definitions of existing plugins, including the extensions. 

In case of no extensions, the JSON file will be loaded by the FE (here the schema indicates as the FE only loads the static file). In case of extension present, the back-end will fake the `plugins.json` reading it and appending the extensions metadata to the list. 

![Extension system](https://docs.google.com/drawings/d/e/2PACX-1vTvQMRZZ-rRnqoP9gXbkWNXPsIirlOArnVN0CvJ3riDNFr0y5bKPsP1dDtFK0xpXJHHMYwkz-1ypxbX/pub?w=682&h=270)

### Support in context editor to browse existing plugins together with plugins from extensions
