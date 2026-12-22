# WiFi Router Control — source

Android app for the Huawei ONT HG8145V5 (WE Egypt, admin UI 192.168.100.1). Arabic UI, RTL, formal Arabic. Package `com.hazem.rm`.

## Status

The complete source for version 1.8.34 is in `router-manager-source-1.8.34.zip` in this repository, with its sha256 below. The ZIP is the authoritative copy of the source.

## Proven toolchain

This tree was built and packaged with exactly these versions:

- JDK 17
- Gradle 8.11.1
- Android Gradle Plugin 8.9.2
- compileSdk 36, targetSdk 36, minSdk 24
- buildToolsVersion "36.0.0"

`android.suppressUnsupportedCompileSdk=36` is set in `gradle.properties`.

## Not in this repository

The release keystore and its password are deliberately absent. Signing happens outside this repository.

## Version

1.8.34 (versionCode 110).

- APK sha256: `b0fda33cf3267b06170cce1ca0d663c75aff932b90751774e0ca564197b22320`
- Source ZIP sha256: `3fa0e929378a6736bf5e87e8702d2c4494624eb6683e2720a2adc2ea683bb07f`
