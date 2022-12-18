This repository is available via [Jitpack.io](https://jitpack.io/#Provismet/Extra-Damage-Enchantments).

## build.gradle
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    modImplementation 'com.github.Provismet:Extra-Damage-Enchantments:${project.extrade_version}'
}
```
The `repositories` block is at the top of the file it is **not** the one at the bottom in `publishing`.

If you do not want to add this project to your `gradle.properties` then replace `${project.extrade_version}` with whatever release tag you wish to use. The [Jitpack page](https://jitpack.io/#Provismet/Extra-Damage-Enchantments) has a list of working tags.

## gradle.properties
```gradle.properties
# Dependencies
    extrade_version = 1.0.2
```

Adding this to your `gradle.properties` is optional, but it reduces how much you will have to edit your `build.gradle` whenever there is a new release.