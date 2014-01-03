## Properties

| Property                        | Default             | Description                                     |
| ------------------------------- | ------------------- | ----------------------------------------------- |
| autoJoinOnStart                 | true                | Blocks until the thread pool is stopped         |
| maxThreads                      | 128                 | Set the maximum number of threads               |
| stopAtShutdown                  | true                | Add Shutdown Hook to Runtime for stop server    |
| stopTimeout                     | 5000                | Shutdown Timeout                                |
| idleTimeout                     | 30000               | Idle Timeout                                    |
| host                            | "0.0.0.0"           | Listen Port                                     |
| port                            | 8080                | Http Port                                       |
| sslPort                         | 8443                | Https Port                                      |
| jettyConnectors                 | JettyConnector.HTTP | Connectors                                      |
| redirectWebAppsOnHttpsConnector | false               | Redirect WebApps on HTTPS Connector             |
| SSLKeyStorePassword             | null                | KeyStore Password for SSL                       |
| SSLKeyStorePath                 | null                | KeyStore Path for SSL                           |
| tempDirectory                   | null                | Runtime Temporary Directory                     |
| persistAppTempDirectories       | false               | Don't delete Temporary WebApp Directories on Start |
| cleanTempDir                    | false               | Delete Runtime Temporary Directory on Start     |
| parentLoaderPriority            | true                | Sets the classloading model for all webapps     |

## Details

### autoJoinOnStart

Blocks until the thread pool is stopped

### maxThreads

Set the maximum number of threads

### stopAtShutdown

Add Shutdown Hook to Runtime for stop server

### stopTimeout

Shutdown Timeout

### idleTimeout

Idle Timeout

### host

Listen Port

### port

Http Port

### sslPort

Https Port

### jettyConnectors

Connectors

### redirectWebAppsOnHttpsConnector

Redirect WebApps on HTTPS Connector

### SSLKeyStorePassword

KeyStore Password for SSL

### SSLKeyStorePath

KeyStore Path for SSL

### tempDirectory

Runtime Temporary Directory

### persistAppTempDirectories

Don't delete Temporary WebApp Directories on Start

### cleanTempDir

Delete Runtime Temporary Directory on Start

### parentLoaderPriority

Sets the classloading model for all webapps
