Requirements
1. GeoServer must have the Authkey plugin installed
1. MapStore2 Database must be reachable by GeoServer (H2 will not work, use PostgreSQL or Oracle)
1. MapStore2 must be reachable by GeoServer

This example will focus on **PostgreSQL** database type  
I am assuming this is a new installation, so no existing user or map will be preserved

Database preparation
1. Follow Geostore readme files to setup a postgresql database (ignore the geostore_test part)
1. Start Tomcat once to make it extract the war file
1. Stop Tomcat
1. Copy the WEB-INF/classes/db-conf/postgres.properties file over the WEB-INF/classes/geostore-database-ovr.properties
1. Start Tomcat

Default user password couples are
 - admin:admin
 - user:user

GeoServer Setup

Follow this https://github.com/geosolutions-it/geostore/tree/master/geoserver
but DO NOT select the 'User Property' as 'Authentication key user mapper'
Select **Web Service** and input the URL as follows

http://<your_hostname>:<mapstore2_port>/mapstore/rest/geostore/session/username/{key}

Examples:
```
http://localhost:36728/mapstore/rest/geostore/session/username/{key}
http://localhost/mapstore2/rest/geostore/session/username/{key}
http://mapstore2.geo-solutions.it/mapstore/rest/geostore/session/username/{key}
```
Note: in the User Groups and Roles Services available options there are "AuthKEY WebService Body Response - UserGroup Service from WebService Response Body" and "AuthKEY REST - Role service from REST endpoint". Ignore them as they are not supported from MapStore2.