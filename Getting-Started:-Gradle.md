# Gradle

---

HDL is currently hosted on [JitPack](https://jitpack.io/#heretere/hdl) so you need to add this as a repository to your Gradle build file.

```groovy
repositories {
    //...
    maven { url 'https://jitpack.io' }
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