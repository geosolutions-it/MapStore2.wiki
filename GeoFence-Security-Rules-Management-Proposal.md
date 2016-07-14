# Introduction

[GeoFence](https://github.com/geoserver/geofence) allow users to define security rules that will control the access to [GeoServer](http://docs.geoserver.org/stable/en/user/index.html) resources.

GeoFence can run as a stand alone application or run inside GeoServer. The standalone version supports more advanced rules that the ones available when using the contained version.

GeoServer community module [GeoFence Server](http://docs.geoserver.org/stable/en/user/community/geofence-server/index.html) is the one responsible to integrate GeoFence inside GeoServer.

The idea behind this proposal is to allow users to define and manage contained GeoFence security rules using MapStore2 UI.

From now on when talking about security rules we will be referring to the security rules available when using GeoFence inside GeoServer and not the rules available in the standalone version.

# GeoFence Security Rules

The structure of a security rule is self explanatory:
```[json]
<Rule id="3">
              <access>ALLOW</access>
              <layer>states</layer
              <priority>0</priority>
              <request>GETMAP</request>
              <service>WMS</service>
              <userName>michaeljfox</userName>
              <workspace>topp</workspace>
      </Rule>
```
