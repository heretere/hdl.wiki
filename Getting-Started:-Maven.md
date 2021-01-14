# Maven

---

HDL is currently hosted on [JitPack](https://jitpack.io/#heretere/hdl) so you need to add this as a repository to your Maven POM file.

```xml
<repositories>
    <!-- ... -->
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

After adding the repository you declare then declare the dependency.

---

```xml
<dependency>
    <groupId>com.github.heretere.hdl</groupId>
    <artifactId>spigot</artifactId>
    <version>Version</version>
</dependency>
```

HDL is split up into multiple modules. In this case, we are using HDL in a spigot plugin, so we use the spigot module.

---

To see how to use HDL in a java file go to [ADD PAGE]().