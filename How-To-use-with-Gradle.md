A Gradle `build.gradle` with a minimal setup to use the `webdav-embedded-server` as an external library in your project:

```gradle
apply plugin: 'java'

dependencies {
    implementation 'io.github.atetzner:webdav-embedded-server:0.2.1'
}
```