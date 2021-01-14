# Runtime Relocations

---

We can relocate dependencies at runtime using annotations or builders. In this tutorial I'll be showing you how to declare relocations
using annotations for a Spigot plugin. (If you would like to see how to use the builders please go [ADD PAGE]().

---

### Main Class

In this previous tutorial [here](https://github.com/heretere/hdl/wiki/Usage%3A-Runtime-Dependencies-with-Annotations/), we saw how to add runtime dependencies to a project using annotations. In this tutorial, we will be declaring relocations for that downloaded dependency so we can ensure compatibility with other plugins.

```java
@MavenRepository("https://repo1.maven.org/maven2/")
@MavenDependency("org|apache|commons:commons-lang3:3.11")
//We declare a relocation by add the package were relocating from and declaring the package we want to relocate to.
@Relocation(from = "org|apache|commons|lang3", to = "com.heretere.example.libs.lang3")
public class ExamplePlugin extends DependencyPlugin {
    @Override public void load() {

    }

    @Override public void enable() {
        
    }

    @Override public void disable() {

    }
}
```

---

Now we need to declare the relocation in our build file as well. HDL only relocates the packages in the downloaded dependencies, it can't do it for the main project since it's already loaded at runtime. We use the build tool to help us solve this issue.

For Gradle, we need to use the shadow jar plugin:
```groovy
plugins {
    //...
    id 'com.github.johnrengelman.shadow' version '6.1.0'
}
```

Then we need to declare the relocation in the `shadowJar` task:

```groovy
shadowJar {
    relocate 'org.apache.commons.lang3', 'com.heretere.example.libs.lang3'
}
```

---

Now your project is ready, just run the `shadowJar` task and put your plugin in the servers plugins' folder. Then, the dependencies are downloaded, relocated, and cached in your plugin's data folder at runtime.