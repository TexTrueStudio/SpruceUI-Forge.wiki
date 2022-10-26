# Build

Just do `./gradlew build` and everything should build just fine!

# Use inside a mod (Unavailable)

You can look at the [SpruceUI test mod] for examples of use.

## Import inside a project

Add this to your `build.gradle` in addition of the base Forge mod `build.gradle`:

### Architectury Loom

```groovy
repositories {
    mavenLocal()
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
        content {
            includeGroup "maven.modrinth"
        }
    }
}
dependencies {
    modImplementation include("maven.modrinth:spruceui-forge:${project.spruceui_version}")
}
```

### ForgeGradle

```groovy
repositories {
    mavenLocal()
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
        content {
            includeGroup "maven.modrinth"
        }
    }
}
dependencies {
    implementation fg.deobf("maven.modrinth:spruceui-forge:${project.spruceui_version}")
}
```
### ForgeGradle Jar-in-Jar
Add the following to `build.gradle`(Not written):

```groovy
jarJar.enable()
jarJar.fromRuntimeConfiguration()

```


You can look [this](https://github.com/MinecraftForge/ForgeGradle/wiki/Dependencies#jar-in-jar).

### gradle.properties
And this to your `gradle.properties`(MC 1.19.x):

```properties
spruceui_version=mc1.19.x-v0.1.0
```

(For the mod version, please go to [this page](https://modrinth.com/mod/spruceui-forge/versions).)
