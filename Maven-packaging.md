## Dependency

```
<dependencies>
  <dependency>
    <groupId>org.teknux</groupId>
    <artifactId>jetty-bootstrap</artifactId>
    <version>1.0.0</version>
  </dependency>
</dependencies>
```

## One Jar (Jar with all dependencies)

You can use maven-shade-plugin :

```
<build>
  ...
  <plugins>
    ...
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-shade-plugin</artifactId>
      <version>2.0</version>
      <executions>
	<execution>
	  <phase>package</phase>
	  <goals>
	    <goal>shade</goal>
	  </goals>
	  <configuration>
	    <createDependencyReducedPom>false</createDependencyReducedPom>
	    <transformers>
	      <transformer
		implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
		<manifestEntries>
		  <Main-Class>org.example.Main</Main-Class>
		</manifestEntries>
	      </transformer>
	    </transformers>
	    <filters>
	      <filter>
		<artifact>*:*</artifact>
		<excludes>
		  <exclude>META-INF/*.SF</exclude>
		  <exclude>META-INF/*.DSA</exclude>
		  <exclude>META-INF/*.RSA</exclude>
		</excludes>
	      </filter>
	    </filters>
	  </configuration>
	</execution>
      </executions>
    </plugin>
    ...
  </plugins>
  ...
</build>
```

## Add War on application

You can copy a war file on your application by using copy-maven-plugin :

```
<build>
  ...
  <plugins>
    ...
    <plugin>
      <groupId>com.github.goldin</groupId>
      <artifactId>copy-maven-plugin</artifactId>
      <version>0.2.5</version>
      <executions>
	<execution>
	  <phase>prepare-package</phase>
	  <goals>
	    <goal>copy</goal>
	  </goals>
	  <configuration>
	    <resources>
	      <resource>
		<targetPath>${project.build.outputDirectory}/webapp</targetPath>
		<stripVersion>true</stripVersion>
		<dependencies>
		  <dependency>
		    <groupId>org.example</groupId>
		    <artifactId>myapp</artifactId>
		    <version>1.0.0-SNAPSHOT</version>
		    <type>war</type>
		  </dependency>
		</dependencies>
	      </resource>
	    </resources>
	  </configuration>
	</execution>
      </executions>
    </plugin>
    ...
  </plugins>
  ...
</build>
```

## Add webapp on Jar

```
<build>
  ...
  <resources>
    <resource>
      <filtering>false</filtering>
      <directory>src/main/resources</directory>
    </resource>
    <resource>
      <directory>src/main/webapp</directory>
      <targetPath>webapp</targetPath>
      <includes>
	<include>**</include>
      </includes>
    </resource>
  </resources>
  ...
</build>
```

## Add logs

```
<build>
  ...
  <dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>jul-to-slf4j</artifactId>
    <version>1.7.5</version>
  </dependency>
  <dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.0.13</version>
  </dependency>
  <dependency>
    <groupId>org.codehaus.janino</groupId>
    <artifactId>janino</artifactId>
    <version>2.6.1</version>
  </dependency>
  ...
</build>
```
