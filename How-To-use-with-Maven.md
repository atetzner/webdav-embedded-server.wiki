A Maven `pom.xml` with a minimal setup to use the `webdav-embedded-server` as an external library in your project:

```xml
<?xml version="1.0"?>
<project>
  <modelVersion>4.0.0</modelVersion>
  <repositories>
    <repository>
      <id>bintray</id>
      <name>bintray</name>
      <url>http://jcenter.bintray.com</url>
    </repository>
    <repository>
      <id>milton</id>
      <name>milton</name>
      <url>http://dl.bintray.com/milton/Milton</url>
    </repository>
  </repositories>
  <groupId>com.mycompany.app</groupId>
  <artifactId>my-app</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>jar</packaging>
  <name>Maven Quick Start Archetype</name>
  <url>http://maven.apache.org</url>
  <dependencies>
    <dependency>
      <groupId>de.bitinsomnia</groupId>
      <artifactId>webdav-embedded-server</artifactId>
      <version>0.1.1</version>
    </dependency>
  </dependencies>
</project>
```
