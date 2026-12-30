# HexYao6/repo

Public software source repository for my jailbreak packages.

## IOSRecorder (Sileo / APT)

- **Source URL**: `https://hexyao6.github.io/repo/iosrecorder/`
- Published files live in [`iosrecorder/`](iosrecorder/): `debs/`, `Packages`, `Packages.gz`, `Release`, `InRelease`, `Release.gpg`
- Public signing key: [`iosrecorder/IOSRecorderRepo.asc`](iosrecorder/IOSRecorderRepo.asc) (`iosrecorder/IOSRecorderRepo.gpg`)

### Usage

Currently published version: **0.4.6** (`com.hexy.iosrecorder`, iphoneos-arm64).


1. Open Sileo -> Sources -> `+` -> enter `https://hexyao6.github.io/repo/iosrecorder/`.
2. Search for `IOSRecorder` and install.

Metadata is generated and signed by `.github/workflows/release.yml` in
[HexYao6/IOSRecorder](https://github.com/HexYao6/IOSRecorder) only after a build artifact has
passed installation, injection, HTTP and real-touch device tests bound to the same commit,
version and DEB SHA256.
