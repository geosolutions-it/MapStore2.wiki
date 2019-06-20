The purpose of this guide is explain how to configure MapStore to allow users to login using LDAP credentials and setup maps permissions based on LDAP user groups. 

# General
Configuring MapStore to use LDAP means to synchronize it's back-end users database with LDAP.
 
MapStore back-end is also known as [GeoStore](https://github.com/geosolutions-it/geostore). 
To configure LDAP with GeoStore you can follow the [Wiki page](https://github.com/geosolutions-it/geostore/wiki/LDAP-Authentication) editing a file called `geostore-spring-security.xml`. 

So the easier way to configure it in mapstore is to follow the instructions for GeoStore editing the `geostore-spring-security.xml` file inside the final war.

