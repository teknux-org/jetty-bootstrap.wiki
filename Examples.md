## Example 1

```
public class Main {
  public static void main(String[] args) throws JettyBootstrapException {
    JettyBootstrap.startSelf();
  }
}
```

## Example 2

```
public class Main {
  public static void main(String[] args) throws JettyBootstrapException {
    JettyBootstrap jettyBootstrap = new JettyBootstrap();
    jettyBootstrap.addWar("/tmp/myApp.war");
    jettyBootstrap.startServer();
  }
}
```

## Example 3

```
public class Main {
  public static void main(String[] args) throws JettyBootstrapException {
    new JettyBootstrap().addResourceWar("/myApp.war").startServer();
  }
}
```

## Example 4

```
public class Main {
  public static void main(String[] args) throws JettyBootstrapException {
    JettyConfiguration jettyConfiguration = new JettyConfiguration();
    jettyConfiguration.setJettyConnectors(JettyConnector.HTTP, JettyConnector.HTTPS);
    jettyConfiguration.setRedirectWebAppsOnHttpsConnector(true);

    JettyBootstrap jettyBootstrap = new JettyBootstrap(jettyConfiguration);
    jettyBootstrap.addResourceStaticContent("/staticResource", "/staticContext");
    jettyBootstrap.addWar("/tmp/myWar.war", "/myApp");
    jettyBootstrap.startServer();
  }
}
```