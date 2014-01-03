## Example 1

```
public class Main {
  public static void main(String[] args) throws JettyBootstrapException {
    JettyBootstrap.startMyself();
  }
}
```

## Example 2

```
public class Main {
  public static void main(String[] args) throws JettyBootstrapException {
    JettyBootstrap jettyBootstrap = new JettyBootstrap();
    jettyBootstrap.addWar(new File("/tmp/myApp.war"));
    jettyBootstrap.startJetty();
  }
}
```

## Example 3

```
public class Main {
  public static void main(String[] args) throws JettyBootstrapException {
    new JettyBootstrap().addResourceWar("/myApp.war").startJetty();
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
    jettyBootstrap.addWar(new File("/tmp/myWar.war"), "/myApp");
    jettyBootstrap.startJetty();
  }
}
```