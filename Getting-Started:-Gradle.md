# Gradle

---

HDL is currently hosted on Maven Central.

```groovy
repositories {
    //...
    mavenCentral()
}
```

---

After adding the repository you then declare the dependency.

```groovy
dependencies {
    //...
    implementation 'com.github.heretere.hdl:spigot:v1.3.1'
}
```

HDL is split up into multiple modules. In this case, we are using HDL in a spigot plugin, so we use the spigot module.

---

To see how to use HDL in a java file go to [ADD PAGE]().