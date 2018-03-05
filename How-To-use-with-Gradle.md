A Gradle `build.gradle` with a minimal setup to use the `webdav-embedded-server` as an external library in your project:

```gradle
apply plugin: 'java'

repositories {
    jcenter()
    maven {
        url "http://dl.bintray.com/milton/Milton"
    }
}

dependencies {
    compile 'de.bitinsomnia:webdav-embedded-server:0.1.1'
}
```