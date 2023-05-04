## Build

Just do `./gradlew build` and everything should build just fine!

## Use inside a mod (Unavailable)

You can look at the [SpruceUI test mod] for examples of use.

## Import inside a project

Add this to your `build.gradle` in addition of the base Forge mod `build.gradle`:

### Architectury Loom

```groovy
repositories {
    maven { url = "https://api.modrinth.com/maven" }
}
dependencies {
     include(modImplementation("maven.modrinth:spruceui-forge:${project.spruceui_version}"))
}
```

### ForgeGradle

```groovy
repositories {
    maven { url = "https://api.modrinth.com/maven" }
}
dependencies {
    implementation fg.deobf("maven.modrinth:spruceui-forge:${project.spruceui_version}")
    include ("maven.modrinth:spruceui-forge:${project.spruceui_version}")
}
```

### gradle.properties
And this to your `gradle.properties`(MC 1.19.x):

```properties
spruceui_version=mc1.19.x-v0.1.0
```

(For the mod version, please go to [this page](https://modrinth.com/mod/spruceui-forge/versions).)
