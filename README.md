# Router Manager — source

Android app for the Huawei ONT HG8145V5 (WE Egypt, admin UI 192.168.100.1). Arabic UI, RTL, formal Arabic.

## Status

The complete source for version 1.8.31 is in `router-manager-source-1.8.31.zip` in this repository, with its sha256 below. The file tree is being committed across follow-up commits; until it is complete, the ZIP is the authoritative copy of the source.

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

1.8.31 (versionCode 107). APK sha256: `fe133ab461a8ca8d5c0a0016ee983f8f5646fa062bb0dfeed0856f753319e363`
