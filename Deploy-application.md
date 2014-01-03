## Deploy War ##

### From FileSystem ###

Deploy a War located on File System :

> JettyBootstrap jettyBootstrap = new JettyBootstrap();

> jettyBootstrap.addWar(new File("/tmp/myApp.war"));

or in a specific Context Path :

> JettyBootstrap jettyBootstrap = new JettyBootstrap();

> jettyBootstrap.addWar(new File("/tmp/myApp.war"), "/myApp");

### From Resource ###

Deploy a War located on Resource :

> JettyBootstrap jettyBootstrap = new JettyBootstrap();

> jettyBootstrap.addResourceWar("/myApp.war");

or in a specific Context Path :

> JettyBootstrap jettyBootstrap = new JettyBootstrap();

> jettyBootstrap.addResourceWar("/myApp.war", "/myApp");

## Deploy Static Content ##

### From FileSystem ###

Deploy a Static Content located on File System :

> JettyBootstrap jettyBootstrap = new JettyBootstrap();

> jettyBootstrap.addStaticContent(new File("/tmp/webapp"));

or in a specific Context Path :

> JettyBootstrap jettyBootstrap = new JettyBootstrap();

> jettyBootstrap.addStaticContent(new File("/tmp/webapp"), "/myApp");

### From Resource ###

Deploy a Static Content located on Resource :

> JettyBootstrap jettyBootstrap = new JettyBootstrap();

> jettyBootstrap.addResourceStaticContent("/webapp");

or in a specific Context Path :

> JettyBootstrap jettyBootstrap = new JettyBootstrap();

> jettyBootstrap.addResourceStaticContent("/webapp", "/myApp");

## Deploy (Static Content + web.xml Descriptor) ##

### From FileSystem ###

Deploy Application located on File System :

> JettyBootstrap jettyBootstrap = new JettyBootstrap();

> jettyBootstrap.add(new File("/tmp/webapp"), "webapp/WEB-INF/web.xml");

"webapp/WEB-INF/web.xml" is the default location of web.xml Descriptor. You can juste set descriptor parameter to null

> JettyBootstrap jettyBootstrap = new JettyBootstrap();

> jettyBootstrap.add(new File("/tmp/webapp"), null);

or in a specific Context Path :

> JettyBootstrap jettyBootstrap = new JettyBootstrap();

> jettyBootstrap.add(new File("/tmp/webapp"), "webapp/WEB-INF/web.xml", "/myApp");

> jettyBootstrap.add(new File("/tmp/webapp"), null, "/myApp");

### From Resource ###

Deploy Application located on Resource :

> JettyBootstrap jettyBootstrap = new JettyBootstrap();

> jettyBootstrap.addResource("/webapp", null);

or in a specific Context Path :

> JettyBootstrap jettyBootstrap = new JettyBootstrap();

> jettyBootstrap.addResource("/webapp", null, "/myApp");

## Deploy Myself ##

Deploy automatically resource "/webapp" with web.xml Descriptor "/webapp/WEB-INF/web.xml"

> jettyBootstrap.addMyself();

or in a specific Context Path :

> jettyBootstrap.addMyself("/myApp");

You can addMyself to with static method on JettyBootstrap Class :

> JettyBootstrap.startMyself()
