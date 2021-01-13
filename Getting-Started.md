# Getting Started

First you need to add hdl to your classpath.

**Maven**
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

```xml
<!-- Just the Core -->
<dependency>
    <groupId>com.github.heretere.hdl</groupId>
    <artifactId>core</artifactId>
    <version>Version</version>
</dependency>

<!--Spigot Version-->
<dependency>
    <groupId>com.github.heretere.hdl</groupId>
    <artifactId>spigot</artifactId>
    <version>Version</version>
</dependency>
```

**Gradle**
```gradle
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}
```
```gradle
//Just the Core
dependencies {
    implementation 'com.github.heretere.hdl:core:Version'
}

//Spigot Version
dependencies {
    implementation 'com.github.heretere.hdl:spigot:Version'
}
```

Else you can find the jar dependencies [here](https://jitpack.io/#heretere/hdl) if you don't use a build automation tool like gradle or maven.