A Maven `pom.xml` with a minimal setup to use the `webdav-embedded-server` as an external library in your project:

```xml
<?xml version="1.0"?>
<project>
    
  <modelVersion>4.0.0</modelVersion>
  
  <groupId>io.github.atetzner</groupId>
  <artifactId>webdav-embedded-server-sample</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>jar</packaging>
  
  <dependencies>
    <dependency>
      <groupId>io.github.atetzner</groupId>
      <artifactId>webdav-embedded-server</artifactId>
      <version>0.2.1</version>
    </dependency>
  </dependencies>
  
</project>
```
