## Deploy War ##

### From FileSystem ###

> jettyBootstrap.addWar(new File("/tmp/myApp.war"));

or in a specific Context Path :

> jettyBootstrap.addWar(new File("/tmp/myApp.war"), "/myApp");

### From Resource ###

> jettyBootstrap.addResourceWar("/myApp.war");

or in a specific Context Path :

> jettyBootstrap.addResourceWar("/myApp.war", "/myApp");

## Deploy Static Content ##

### From FileSystem ###

> jettyBootstrap.addStaticContent(new File("/tmp/webapp"));

or in a specific Context Path :

> jettyBootstrap.addStaticContent(new File("/tmp/webapp"), "/myApp");

### From Resource ###

> jettyBootstrap.addResourceStaticContent("/webapp");

or in a specific Context Path :

> jettyBootstrap.addResourceStaticContent("/webapp", "/myApp");

## Deploy (Static Content + Descriptor web.xml) ##

### From FileSystem ###

> jettyBootstrap.add(new File("/tmp/webapp"), "webapp/WEB-INF/web.xml");

> jettyBootstrap.add(new File("/tmp/webapp"), null);

or in a specific Context Path :

> jettyBootstrap.add(new File("/tmp/webapp"), "webapp/WEB-INF/web.xml", "/myApp");

> jettyBootstrap.add(new File("/tmp/webapp"), null, "/myApp");

### From Resource ###

> jettyBootstrap.addResource("/webapp", "webapp/WEB-INF/web.xml");

> jettyBootstrap.addResource("/webapp", null);

or in a specific Context Path :

> jettyBootstrap.addResource("/webapp", "webapp/WEB-INF/web.xml", "/myApp");

> jettyBootstrap.addResource("/webapp", null, "/myApp");
