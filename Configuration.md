## Properties

| Property                        | Default             | Description                                     |
| ------------------------------- | ------------------- | ----------------------------------------------- |
| autoJoinOnStart                 | true                | Blocks until the thread pool is stopped.        |
| maxThreads                      | 128                 | Set the maximum number of threads.              |
| stopAtShutdown                  | true                | Add Shutdown Hook to Runtime for stop server    |
| stopTimeout                     | 5000                | Shutdown Timeout                                |
| idleTimeout                     | 30000               | Idle Timeout                                    |
| host                            | "0.0.0.0"           | Listen Port                                     |
| port                            | 8080                | Http Port                                       |
| sslPort                         | 8443                | Https Port                                      |
| jettyConnectors                 | JettyConnector.HTTP | Connectors                                      |
| redirectWebAppsOnHttpsConnector | false               | Redirect WebApp on HTTPS Connector              |
| SSLKeyStorePassword             | null                | KeyStore Password for SSL                       |
| SSLKeyStorePath                 | null                | KeyStore Path for SSL                           |
| tempDirectory                   | null                | Runtime Temporary Directory                     |
| persistAppTempDirectories       | false               | Don't delete Temporary WebApp Directories on Start |
| cleanTempDir                    | false               | Delete Runtime Temporary Directory on Start     |
| parentLoaderPriority            | true                | Sets the classloading model for all webapps     |
