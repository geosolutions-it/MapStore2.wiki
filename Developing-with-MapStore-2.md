# Folders structure

This is the overall framework folder structure:

```
+-- package.json
+-- pom.xml
+-- build.sh
+-- karma.conf.js
+-- tests.webpack.js
+-- webpack.config.js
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
        +-- components (ReactJS components)
        |   +-- category
        |   |   +-- <component>.jsx (ReactJS component)
        |   |   +-- ...
        |   |   +-- __tests__       (unit tests folder)
        |   |       +-- <component>-test.jsx 
        |   +-- ...
        +-- actions    (Flux actions)
        +-- stores     (Flux stores)
        +-- examples   (example applications)
             +-- viewer
             |   +-- index.html
             |   +-- app.jsx
             |   +-- ...
             +-- ...
```