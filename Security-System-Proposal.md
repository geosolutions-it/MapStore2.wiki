# Introduction
When accessing externals resources we may need to provide some kind of authentication. The needed authentication will depend on the type of resource we are accessing, some resources may require a simple basic authentication others may require a more specific one like GeoServer authkey.

We should be able to configure in a centralized way which authentication mechanism should be used based on a request URL.

# Authentication Rules
Authentication rules will allow us to configure which authentication mechanism should be used when requesting a certain URL. Authentication rules will be provided as a configuration property and will look like this:

```
{
  "authenticationRules": [
    {
      "urlPattern": "*?geoserver.*",
      "authentication": "basic",
      "priority": 0
    },
    {
      "urlPattern": ".*89.114.15.450.*?geoserver.*",
      "authentication": "authkey",
      "priority": 1
    }
  ]
}
```

The authentication rules will be applied by their priority order. In the example above we are configuring that basic authentication should be used to access GeoServer instances except for a specific instance where authkey mechanism should be used instead.


The SecurityUtils.js class should provided the helper methods need to deal with the authentication rules. Given a request URL we should be able to get back the needed authentication method. Given a request URL and an axios configuration object we should be able to get back the axios configuration object setup with the proper authentication mechanism.