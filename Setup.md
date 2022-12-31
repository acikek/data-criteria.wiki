Add the Modrinth repository to your `build.gradle`:

```gradle
repositories {
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
        content {
            includeGroup "maven.modrinth"
        }
    }
}
```

Then add the following to your dependencies:

```gradle
dependencies {
    modImplementation include("maven.modrinth:data-criteria:${project.datacriteria_version}")
}
```

`include` will integrate Data Criteria into your mod jar.

The latest version along with its ID can be found [here](https://modrinth.com/mod/data-criteria/versions).