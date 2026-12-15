# rym-usixExtractor

Extractor engine used by [rym-usix](https://github.com/riy4nk/rym-usix).

This repository is derived from [BlazifyExtractor](https://github.com/rajendra7169/BlazifyExtractor) by Rajendra Pandey and upstream contributors. The upstream implementation, notices, and GPL-3.0 license are retained. Changes here do not claim ownership of the original work.

## Modules

- `extractor`: media extraction and metadata.
- `timeago-parser`: localized relative-time parsing.

## Use from Gradle

Add JitPack and the published artifact:

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    implementation("com.github.riy4nk.rym-usixExtractor:extractor:v1.0.0")
}
```

## Build

Requires JDK 11 or newer.

```bash
./gradlew build
```

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).
