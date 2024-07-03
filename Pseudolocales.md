Android supports testing your app with pseudolocales. Take advantage of this!

Supported pseudolocales:
- `ar-XB` -> Arabic (Pseudo-Accents, bi-directional)
- `en-XA` -> English (Pseudo-Accents)

## Configuration

build.gradle.kts
```kotlin
android {
  defaultConfig {
    resourceConfigurations.addAll(
      listOf(
        "ar-XB",
        "en-XA",
    )
  }

  buildTypes {
    debug {
      isPseudoLocalesEnabled = true
    }
  }
}

```