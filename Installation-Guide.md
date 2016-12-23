# Version 2.0.0
## Requirements
* Java 6 as JDK
* Checkstyle Version 6.5

## Eclipse
In order to get the stereotype checker plugin running in eclipse, an appropriate checkstyle plugin version has to be installed.
* Therefore download the correct update-site from [Sourceforge](https://sourceforge.net/projects/eclipse-cs/files/Eclipse%20Checkstyle%20Plug-in/)
    * For Version 2.0.0 of the stereotype checker you should use the version 6.5.0 of checkstyle plugin.
* Add the update site for the stereotype checker. 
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
      <configuration>
        <configLocation>checkstyle.xml</configLocation>
      </configuration>
      <dependencies>
        <dependency>
          <groupId>com.puppycrawl.tools</groupId>
          <artifactId>checkstyle</artifactId>
          <version>6.5</version>
        </dependency>
        <dependency>
          <groupId>info.novatec.ita</groupId>
          <artifactId>stereotype.check.plugin</artifactId>
          <version>2.0.0</version>
        </dependency>
      </dependencies>
    </plugin>
  </plugins>
</build>
<reporting>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-checkstyle-plugin</artifactId>
      <version>2.10</version>
      <configuration>
        <configLocation>checkstyle.xml</configLocation>
      </configuration>
    </plugin>
  </plugins>
</reporting>
```
See [Configuration Guide](Configuration Guide) how to configure checkstyle.xml and the stereotype checker
