# Birdie for Android — preview builds

This repository holds preview builds of the Birdie Android app, for early testing. They may be unstable. The official app will be on Google Play.

- Download the latest preview: [Releases](https://github.com/Lucas260812/birdie-android-preview/releases/latest) or [birdieconnected.com/download](https://birdieconnected.com/download/)
- The preview app is called **Birdie Preview** (`com.birdietech.birdie.preview`) and installs alongside the Google Play app.
- Each release has `android-preview.json` describing the build (version, size, SHA-256, download link).

Help: support@birdieconnected.com

## Marker firmware

The Birdie apps (iOS and Android) read [`firmware/latest.json`](firmware/latest.json) to find the newest Marker firmware. Each firmware file is attached to a `firmware-<device number>-<version>` release. To ship new firmware: upload the `.bin` to a new release, then update `version`, `url`, `byteCount` and `sha256` in `firmware/latest.json`. The apps only accept download links under this repository's releases and refuse a file whose size or SHA-256 doesn't match.
