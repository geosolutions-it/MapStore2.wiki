> **NOTE** this is a draft and the jetty plugin still need to be committed 

# Run or debug server side part using mvn and eclipse
To run or debug the server side part of MapStore we suggest to use jetty:run plugin. 
This guide explains how to do it with Eclipse. This procedure is tested with Eclipse Luna. 

# Run the server side part

you can simply run the server side part using `mvn jetty:run` command
## Enable Remote Debugging with jetty:run 
This is a useful procedure to debug
Set the maven options as following : 
```
# Linux 
MAVEN_OPTS="-Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,address=4000,server=y,suspend=y"
```
```
# Windows# Setup eclipse project project

* Run eclipse plugin
```
mvn eclipse:eclipse
```
* Import the project in eclipse from **File --> Import** 
* Then select Existing project into the Workspace
* Select root directory as "web" (to avoid eclipse to iterate over all node_modules directories looking for eclipse project) 
* import the project
set MAVEN_OPTS=-Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,address=4000,server=y,suspend=y
```

then run 
```
mvn jetty:run
```

Because of the option `suspend=y` the server will wait for the debug connection at port 4000 (`address=4000`)

### Setup eclipse project project

* Run eclipse plugin
```
mvn eclipse:eclipse
```
* Import the project in eclipse from **File --> Import** 
* Then select Existing project into the Workspace
* Select root directory as "web" (to avoid eclipse to iterate over all node_modules directories looking for eclipse project) 
* import the project

### Start Debugging with eclipse
* Start Eclipse and open **Run --> Debug Configurations ** 
* Create a new Remote Java Application selecting the project "mapstore-web" setting:
  * host localhost
  * port 4000 
  * Click on *Debug* 
Jetty will continue to start and remote debugging is now available. 

