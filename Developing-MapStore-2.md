# Folders organization

This is the overall framework folder structure:

```
+-- package.json
+-- pom.xml
+-- build.sh
+-- ...
+-- geostore (submodule)
+-- web      (MapStore2 maven module)
    +-- pom.xml
    +-- index.html (demo application home page)
    +-- src        (maven java webapp src folder)
    |   +-- main
    |   |   +-- java
    |   |   +-- resources
    |   |   +-- webapp
    |   +-- test
    |        +-- java
    |        +-- resources    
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