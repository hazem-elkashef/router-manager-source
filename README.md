# WiFi Router Control — source

Android app for the Huawei ONT HG8145V5 (WE Egypt, admin UI 192.168.100.1). Arabic UI, RTL, formal Arabic. Package `com.hazem.rm`.

## Status

The complete source for version 1.8.34 is in `router-manager-source-1.8.34.zip` in this repository, with its sha256 below. The ZIP is the authoritative copy of the source.

## Proven toolchain

This tree was built and packaged with exactly these versions:

- JDK 17
- compileSdk 36, targetSdk 36, minSdk 24

Build without Gradle: `aapt2 compile/link` → `javac` → `d8` → `zipalign` → `apksigner`. The exact commands are in `build4.sh`.

## Not in this repository

The release keystore and its password are deliberately absent, and the build scripts read the keystore password from the `RM_KS_PASS` environment variable. Signing happens outside this repository.

## Version

1.8.34 (versionCode 110).

- APK sha256: `b0fda33cf3267b06170cce1ca0d663c75aff932b90751774e0ca564197b22320`
- Source ZIP sha256: `e746ddc6cf938c5796bb4fb62c4e1552994844c281e890919d9b9ffc8fa16e68`
