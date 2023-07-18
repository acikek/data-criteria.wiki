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

You must also add [MixinExtras](https://github.com/LlamaLad7/MixinExtras) to your `build.gradle`. **Data Criteria `1.0.1` does not function without it.**<br>
See how to set up MixinExtras for your project [here](https://gist.github.com/LlamaLad7/ec597b6d02d39b8a2e35559f9fcce42f).

