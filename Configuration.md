## Usage

You can configure Jetty Bootstrap using System Properties, a configuration object or both.

The library provides two configuration class to ease Jetty configuration :
* _JettyConfiguration_ class is the simple implementation of _IJettyConfiguration_ interface and does not support Java System Properties to lookup for configuration values, it has default values and provide necessary getters and setters for each of them.

* _PropertiesJettyConfiguration_ class extends _JettyConfiguration_ and provide System Properties support. It first loads properties found on the system and then you are free to override these values using the class setters as you would do with _JettyConfiguration_ class.

By default, when no instance of _IJettyConfiguration_ interface is passed by argument to _JettyBootstrap_ constructor, Java System Properties applies since _PropertiesJettyConfiguration_ is used internally.

**Sample**

* Java System Properties usage

Simply instantiate Jetty Bootstrap using the empty constructor as follow :
```
JettyBootstrap jettyBootstrap = new JettyBootstrap()
```

Set a property on the command line as follow :
```
java -Dport=9999 -jar ...
```

or by code from your application :
```
System.setProperty("port", "9999");
```

* JettyConfiguration class usage :

First create a new instance of JettyConfiguration, set the required settings using appropriate setter(s) and pass the configuration object to the JettyBootstrap constructor.
```
JettyConfiguration jettyConfiguration = new JettyConfiguration();
jettyConfiguration.setPort(9999);
JettyBootstrap jettyBootstrap = new JettyBootstrap(jettyConfiguration);
```

## Properties

| Property                        | Default                              | Description                    |
| ------------------------------- | ------------------------------------ | ------------------------------ |
| autoJoinOnStart                 | true                                 | Blocks until the thread pool is stopped |
| maxThreads                      | 128                                  | Set the maximum number of threads Jetty is allowed to use |
| stopAtShutdown                  | true                                 | Gracefully stops Jetty when the main application stops. This is done via a registered shutdown hook. (Support CTRL+C) |
| stopTimeout                     | 5000                                 | Jetty Shutdown Timeout                             |
| idleTimeout                     | 30000                                | Jetty Idle Timeout                             |
| host                            | "0.0.0.0"                            | Host Jetty listens on                                |
| port                            | 8080                                 | Jetty Http Port                                |
| sslPort                         | 8443                                 | Jetty Https Port                                |
| jettyConnectors                 | JettyConnector.HTTP                  | Jetty Connectors                          |
| redirectWebAppsOnHttpsConnector | false                                | Redirect Web Applications on HTTPS Connector. When true, this will all requests made on HTTP to HTTPS.
| sslKeyStorePassword             | null                                 | KeyStore Password used for SSL                                 |
| sslKeyStorePath                 | Generated if necessary               | KeyStore file Path used for SSL                                 |
| tempDirectory                   | JettyBootstrap.TEMP_DIRECTORY_JARDIR | Runtime Temporary Directory. Basically used to deploy applications (.temp directory at application root)  |
| persistAppTempDirectories       | false                                | When true, do not delete Temporary WebApp Directories at the application Startup  |
| cleanTempDir                    | false                                | Delete Runtime Temporary Directory at application Startup  |
| parentLoaderPriority            | true                                 | Sets the Jetty classloading model for all webapps |
| throwIfStartupException         | true                                 | [Since v1.0.3] Set whether or not the server should stop when a web application startup fails |
| maxInactiveInterval             | -1                                   | [Since v1.0.4] Max period of inactivity, after which the session is invalidated, in seconds |
## Details

### autoJoinOnStart

Blocks until the thread pool is stopped

**e.g.**

`jettyConfiguration.setAutoJoinOnStart(true);`

`System.setProperty("autoJoinOnStart", "true");`

### maxThreads

Set the maximum number of threads

**e.g.**

`jettyConfiguration.setMaxThreads(128);`

`System.setProperty("maxThreads", "128");`

### stopAtShutdown

Add Shutdown Hook to Runtime for stop server

**e.g.**

`jettyConfiguration.setStopAtShutdown(true);`

`System.setProperty("stopAtShutdown", "true");`

### stopTimeout

Shutdown Timeout

**e.g.**

`jettyConfiguration.setStopTimeout(5000);`

`System.setProperty("stopTimeout", "5000");`

### idleTimeout

Idle Timeout

**e.g.**

`jettyConfiguration.setIdleTimeout(30000);`

`System.setProperty("idleTimeout", "30000");`

### host

Listen Host

**e.g.**

`jettyConfiguration.setHost("0.0.0.0");`

`System.setProperty("host", "0.0.0.0");`

### port

Http Port

**e.g.**

`jettyConfiguration.setPort(8080);`

`System.setProperty("port", "8080");`

### sslPort

Https Port

**e.g.**

`jettyConfiguration.setSslPort(8443);`

`System.setProperty("sslPort", "8443");`

### jettyConnectors

Connectors

**Values**

* JettyConnector.HTTP : Connector on Property port
* JettyConnector.HTTPS : SSL connector on Property sslPort

**e.g.**

`jettyConfiguration.setJettyConnectors(JettyConnector.HTTP);`

`jettyConfiguration.setJettyConnectors(JettyConnector.HTTPS);`

`jettyConfiguration.setJettyConnectors(JettyConnector.HTTP, JettyConnector.HTTPS);`

`System.setProperty("connectors", "HTTP");`

`System.setProperty("connectors", "HTTPS");`

`System.setProperty("connectors", "HTTP,HTTPS");`

### redirectWebAppsOnHttpsConnector

Redirect WebApps on HTTPS Connector

To use this option, you need to set HTTP and HTTPS Connectors

**e.g.**

`jettyConfiguration.setRedirectWebAppsOnHttpsConnector(false);`

`System.setProperty("redirectWebAppsOnHttpsConnector", "false");`

### sslKeyStorePassword

KeyStore Password for SSL

**e.g.**

`jettyConfiguration.setSslKeystorePassword("myPassword");`

`System.setProperty("sslKeystorePassword", "myPassword");`

### sslKeyStorePath

KeyStore Path for SSL

If connector HTTPS is setted and this property is null, a new keystore is automatically generated

**e.g.**

`jettyConfiguration.setSslKeystorePath("/tmp/myApp.keystore");`

`System.setProperty("sslKeystorePath", "/tmp/myApp.keystore");`

### tempDirectory

Runtime Temporary Directory

**Values**

* JettyBootstrap.TEMP_DIRECTORY_JARDIR : Temp Directory will be create near jar
* JettyBootstrap.TEMP_DIRECTORY_SYSTEM : Temp Directory will be create in System Temp Directory
* Free Value

**e.g.**

`jettyConfiguration.setTempDirectory("/tmp/myAppTemp");`

`jettyConfiguration.setTempDirectory(JettyBootstrap.TEMP_DIRECTORY_JARDIR);`

`jettyConfiguration.setTempDirectory(JettyBootstrap.TEMP_DIRECTORY_SYSTEMP);`

`System.setProperty("tempDirectory", "/tmp/myAppTemp");`

### persistAppTempDirectories

Don't delete Temporary WebApp Directories on Start

**e.g.**

`jettyConfiguration.setPersistAppTempDirectories(false);`

`System.setProperty("persistAppTempDirectories", "false");`

### cleanTempDir

Delete Runtime Temporary Directory on Start

**e.g.**

`jettyConfiguration.setCleanTempDir(false);`

`System.setProperty("cleanTempDir", "false");`

### parentLoaderPriority

Sets the classloading model for all webapps

**e.g.**

`jettyConfiguration.setParentLoaderPriority(true);`

`System.setProperty("parentLoaderPriority", "true");`

### throwIfStartupException [Since v1.0.3]

Set whether or not the server should stop when a web application startup fails

**e.g.**

`jettyConfiguration.setThrowIfStartupException(true);`

`System.setProperty("throwIfStartupException", "true");`

### maxInactiveInterval [Since v1.0.4]

Max period of inactivity, after which the session is invalidated, in seconds

**e.g.**

`jettyConfiguration.setMaxInactiveInterval(-1);`

`System.setProperty("maxInativeInterval", "-1");`