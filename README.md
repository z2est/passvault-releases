# PassVault

A password and secrets manager that works entirely on your device, with no cloud.

## Download

Get the `.dmg` from [Releases](https://github.com/z2est/passvault-releases/releases/latest). Do not install files downloaded from anywhere else.

- Apple Silicon Mac (M1 or later), macOS 11 or later

## Install

1. Open the `.dmg` and drag PassVault to Applications.
2. Open PassVault from the Applications folder.

If you see "unidentified developer" or "is damaged and can't be opened", do not open it. Delete the file.

## Verify the download (optional)

With the `.dmg` open, run this in Terminal:

```bash
codesign -dv "/Volumes/PassVault 0.1.0/PassVault.app" 2>&1 | grep TeamIdentifier
```

It must print `TeamIdentifier=6YQ436K769`. If it does not, do not install.
