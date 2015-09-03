# Folders structure

This is the overall framework folder structure:

```
+-- package.json
+-- pom.xml
+-- build.sh
+-- karma.conf.*.js
+-- tests.webpack.js
+-- webpack.config.js
+-- prod-webpack.config.js
+-- .eslintrc
+-- .editorconfig
+-- .travis.yml
+-- ...
+-- geostore (submodule)
+-- web      (MapStore2 maven module)
    +-- pom.xml
    +-- src        (maven java webapp src folder)
    |   +-- main
    |   |   +-- java
    |   |   +-- resources
    |   |   +-- webapp
    |   +-- test
    |        +-- java
    |        +-- resources   
    +-- client
    |   +-- index.html (demo application home page) 
        +-- containers (ReactJS High Order Components)
        +-- components (ReactJS dumb components)
        |   +-- category
        |   |   +-- <component>.jsx (ReactJS component)
        |   |   +-- ...
        |   |   +-- __tests__       (unit tests folder)
        |   |       +-- <component>-test.jsx 
        |   +-- ...
        +-- actions    (Redux actions)
        +-- reducers   (Redux reducers)
        +-- stores     (Redux stores)
        +-- translations (i18n localization files)
        |  +-- data.en-US
        |  ...
        +-- examples   (example applications)
             +-- viewer
             |   +-- index.html
             |   +-- app.jsx
             |   +-- containers (app specific HOC)
             |   +-- components (app specific dumb components)
             |   +-- stores     (app specific stores)
             |   +-- reducers   (app specific reducers)
             |   +-- ...
             +-- ...
```
# Organizing your application
Writing a new MapStore2 based application can be done following these steps:
 * create a new folder for the application, inside the MapStore2 directory tree (e.g. web/client/examples/myapp), and the following folder structure:

```
+-- myapp
    +-- index.html
    +-- app.jsx
    +-- containers
    |   +-- myapp.jsx
    +-- stores
        +-- myappstore.js
```
 * create an **index.html** file inside the application folder

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8">
        <meta http-equiv="Content-Type" content="text/html;charset=ISO-8859-1">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>MyApp</title>
        <link rel="stylesheet" href="http://cdnjs.cloudflare.com/ajax/libs/leaflet/0.7.3/leaflet.css" />
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
        <style>
        html, body, #container, #map {
            position:absolute;
            width: 100%;
            height: 100%;
            margin: 0;
            padding: 0;
        }

        </style>
    </head>
    <body>
        <div id="container"></div>
        <script src="../../dist/mapstore-commons.js"></script>
        <script src="../../dist/myapp.js"></script>
    </body>
</html>
```
 * create an **app.jsx** ReactJS component for the app

```javascript
var React = require('react');

var Provider = require('react-redux').Provider;

// include application component
var MyApp = require('./containers/MyApp');
var url = require('url');

var loadMapConfig = require('../../actions/config').loadMapConfig;
var ConfigUtils = require('../../utils/ConfigUtils');

// initializes Redux store
var store = require('./stores/myappstore');

// reads parameter(s) from the url
const urlQuery = url.parse(window.location.href, true).query;

// get configuration file url (defaults to config.json on the app folder)
const { configUrl, legacy } = ConfigUtils.getConfigurationOptions(urlQuery, 'config', 'json');

// dispatch an action to load the configuration from the config.json file
store.dispatch(loadMapConfig(configUrl, legacy));

// Renders the application, wrapped by the Redux Provider to connect the store to components
React.render(
    <Provider store={store}>
        {() => <MyApp />}
    </Provider>,
    document.getElementById('container')
);
```