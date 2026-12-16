# RYM Usix Extractor

A Java-based media extraction library that powers [RYM Usix](https://github.com/riy4nk/rym-usix). It provides the extraction components and supporting utilities used by the app.

## Modules

| Module | Description |
| --- | --- |
| `extractor` | Media extraction, stream information, and metadata handling. |
| `timeago-parser` | Parsing localized relative-time strings. |

## Add as a Gradle dependency

Add JitPack to your repositories:

```kotlin
repositories {
    maven("https://jitpack.io")
}
```

Then add the extractor module:

```kotlin
dependencies {
    implementation("com.github.riy4nk.rym-usixExtractor:extractor:v1.0.0")
}
```

Use a published tag that is available on JitPack.

## Build from source

**Requirements:** JDK 11 or newer.

Clone the repository and run:

```bash
git clone https://github.com/riy4nk/rym-usixExtractor.git
cd rym-usixExtractor
./gradlew build
```

On Windows, use `gradlew.bat build`.

## Relationship to RYM Usix

This repository contains the extractor library used by the RYM Usix Android application. The app repository is available at [riy4nk/rym-usix](https://github.com/riy4nk/rym-usix).

## License and notices

Licensed under the GNU General Public License v3.0 (GPL-3.0). See [LICENSE](LICENSE) for the full license text. Copyright notices and required attributions for upstream open-source components remain applicable.
