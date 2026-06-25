# EmoSonic Releases

This repository hosts public release assets for **EmoSonic**, a cross-platform Subsonic-compatible music player.

The source code is maintained in the private development repository. This repository is intentionally kept lightweight and is used only as the public download/update channel for packaged client builds.

## Downloads

Download the latest version from the **Releases** page:

- Android: `emosonic_android_v<version>.apk`
- Windows: `emosonic_windows_v<version>_setup.exe`

Each release also includes `.sha256` checksum files for verifying package integrity.

## Update channel

EmoSonic builds produced by GitHub Actions are configured to check updates from this repository through GitHub Releases.

Local/manual release scripts in the source repository may still use the legacy Supysonic release endpoint. This repository is mainly for CI-built public release packages.

## Version format

Release tags use the Flutter version format:

```text
v<buildName>+<buildNumber>
```

Example:

```text
v1.0.5+19
```

Asset naming follows the same version:

```text
emosonic_android_v1.0.5+19.apk
emosonic_android_v1.0.5+19.apk.sha256
emosonic_windows_v1.0.5+19_setup.exe
emosonic_windows_v1.0.5+19_setup.exe.sha256
```

## Integrity verification

Checksum files are generated during the release workflow. To verify a downloaded file:

### Windows PowerShell

```powershell
Get-FileHash .\emosonic_windows_v1.0.5+19_setup.exe -Algorithm SHA256
Get-Content .\emosonic_windows_v1.0.5+19_setup.exe.sha256
```

### Linux / macOS

```bash
sha256sum -c emosonic_android_v1.0.5+19.apk.sha256
```

## Repository purpose

This repository is for release distribution only:

- No application source code is stored here.
- Issues and feature requests should be handled in the main project workflow.
- Release assets are generated automatically by GitHub Actions.

## Related project

Main project repository:

```text
https://github.com/jsdfhasuh/emosonic
```
