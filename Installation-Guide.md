# Version 2.0.0
## Requirements
* Java 6 as JDK (Java 7 and 8 will not work with Version 2.0.0) 
* Checkstyle Version 6.5

## Eclipse
In order to get the stereotype checker plugin running in eclipse, an appropriate checkstyle plugin version has to be installed. So install the eclipse checkstyle plugin first from the downloaded update site and afterwards the steretype checker from the update site given below.
* Download the correct update-site for the eclipse checkstyle plugin from [Sourceforge](https://sourceforge.net/projects/eclipse-cs/files/Eclipse%20Checkstyle%20Plug-in/)
    * For Version 2.0.3 of the stereotype checker you should use the version 6.5.0 of checkstyle plugin.
* Add the update site for the stereotype checker and install it. 
    * "Help -> Install new Software -> Add" : http://www.novatec-gmbh.de/updatesite/ita/stereotype-check/

See [Configuration Guide](Configuration Guide) how to configure checkstyle.xml and the stereotype checker

## Maven
Add this to your maven pom.xml
```    
<build>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-checkstyle-plugin</artifactId>
      <version>2.10</version>
      <executions>
        <execution>
          <id>validate</id>
            <configuration>
              <configLocation>checkstyle.xml</configLocation>
              <consoleOutput>true</consoleOutput>
            </configuration>
            <goals>
              <goal>check</goal>
            </goals>
        </execution>
      </executions>
      <dependencies>
        <dependency>
          <groupId>com.puppycrawl.tools</groupId>
          <artifactId>checkstyle</artifactId>
          <version>6.5</version>
        </dependency>
        <dependency>
          <groupId>info.novatec.ita</groupId>
          <artifactId>stereotype.check.plugin</artifactId>
          <version>2.0.3</version>
        </dependency>
      </dependencies>
    </plugin>
  </plugins>
</build>
```

## Gradle

...

See [Configuration Guide](Configuration Guide) how to configure checkstyle.xml and the stereotype checker
