![MapStore Logo](https://github.com/geosolutions-it/MapStore2/blob/master/MapStore2.png)

**[MapStore](http://mapstore2.geo-solutions.it/)** is a framework to build _web mapping_ applications using standard mapping libraries, such as _OpenLayers 3_ and _Leaflet_.

MapStore  has several example applications:

 * **[MapViewer](http://mapstore2.geo-solutions.it/mapstore/)** is a simple viewer of preconfigured maps (optionally stored in a database using GeoStore)
 * **[Scalebar Example](http://mapstore2.geo-solutions.it/mapstore/examples/scalebar/)**
 * **[Layer Tree Example](http://mapstore2.geo-solutions.it/mapstore/examples/layertree/)**
 * **[Mouse Position Game](http://mapstore2.geo-solutions.it/mapstore/examples/mouseposition/)**
 * **MapPublisher TODO** has been developed to create, save and share in a simple and intuitive way maps and mashups created selecting contents by server like OpenStreetMap, Google Maps, MapQuest or specific servers provided by your organization or third party.

MapStore 2 is based on OpenLayers 3, Leaflet and ReactJS, and is licensed under the GPLv3 license.

# Download
Download the latest release (2016.04.00) from [here](https://github.com/geosolutions-it/MapStore2/releases/download/2016.04.00/mapstore.war).

[All the releases](https://github.com/geosolutions-it/MapStore2/releases)

# Quick Start

After downloading the MapStore2 war file, install it in your java web container (e.g. Tomcat), with usual procedures for the container (normally you only need to copy the war file in the webapps subfolder).

If you don't have a java web container you can download Apache Tomcat from [here](https://tomcat.apache.org/download-70.cgi) and install it. You will also need a Java7 [JRE](http://www.oracle.com/technetwork/java/javase/downloads/jre7-downloads-1880261.html)

Then you can access MapStore2 using the following URL (assuming the web container is on the standard 8080 port):

[http://localhost:8080/mapstore](http://localhost:8080/mapstore)

Use the default credentials (admin / admin) to login and start creating your maps!
# Documentation
 * [Developers Guide](https://github.com/geosolutions-it/MapStore2/wiki/Developers-Guide)
 * [Users Guide] TBD
 * [Release Checklist](https://github.com/geosolutions-it/MapStore2/wiki/Release-Checklist)