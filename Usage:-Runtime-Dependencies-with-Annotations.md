# Runtime Dependencies

---

Runtime dependencies can be created using annotations or builders. In this tutorial I'll be showing you how to declare dependencies using annotations for a Spigot plugin. (If you would like to see how to use the builder's please go [ADD PAGE]().

---

### Main class

In this tutorial I'll show you how it looks to declare a runtime dependency using annotations. We'll be adding Apache Commons Lang3
as a runtime dependency to this project.

```java
//Adding this is optional, maven central is included by default.
//Decided to add it for the tutorial so you can see what it looks like to declare a repository.
@MavenRepository("https://repo1.maven.org/maven2/")
//We declare the dependency in groupid:artifactid:version style like a single line Gradle dependency.
@MavenDependency("org|apache|commons:commons-lang3:3.11")
public class ExamplePlugin extends DependencyPlugin {
    @Override public void load() {

    }

    @Override public void enable() {
        
    }

    @Override public void disable() {

    }
}
```

DependencyPlugin is provided by the spigot module. This class extends JavaPlugin and will first download and load the annotated dependencies before calling the provided methods.

---

Now we need to declare the dependency in our build file as well, so we can use it in our project.
This particular example is in a Gradle build file.

```groovy
dependencies {
    compileOnly group: 'org.apache.commons', name: 'commons-lang3', version: '3.11'
}
```

We declare it as a `compileOnly` dependency instead of `compile`, because HDL will be downloading this dependency at runtime. This tells Gradle not to package it with the project.

---

This is only half of what we need to do though. In order to ensure compatibility with other projects we also need to define some relocations.
Relocations ensure that are imported Apache Commons Lang3 dependency doesn't get overwritten or overwrote by another version of Apache Commons Lang3 on the class path.

---

To see how to properly declare runtime relocations go [ADD PAGE]().

