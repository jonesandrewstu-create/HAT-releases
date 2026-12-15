# HAT: releases

This repository only holds HAT's installers for Windows and Mac, their SHA-256 checksums and release notes. HAT's
source code is private and isn't here.

## Download

Get HAT from the HAT website's Download page: https://hat.hat-backend.workers.dev/download. It links to the latest
approved release here, for Windows and for Mac (one file for Macs with an Apple chip, one for Intel Macs).

## The beta isn't code-signed yet

**Windows** may show "Windows protected your PC", and the installer's publisher shows as "Unknown publisher". That
notice appears for apps that aren't code-signed; it isn't a virus alert. Never turn off Windows security to install
HAT. Check the file instead.

**A Mac** says it can't check HAT the first time you open it, because the Mac beta isn't signed with an Apple developer
certificate or notarized by Apple. Apple hasn't reviewed it, and it's your decision whether to open it. If you do, use
Apple's own way: System Settings, Privacy & Security, scroll down to Security, Open Anyway. Never turn off your Mac's
security to install HAT, and never paste Terminal commands to get around the notice. Check the file first.

The Mac version needs macOS 13 or later. Each download was built, opened and started on one of GitHub's Mac machines
of its own kind (Apple chip, Intel). It hasn't been used day to day on a Mac yet.

## Check your download

**Windows:** open PowerShell in the folder with the download and run:

```powershell
Get-FileHash .\HAT-Setup-<version>.exe -Algorithm SHA256
```

**Mac:** open Terminal and run (use `x64` in place of `arm64` for the Intel file):

```sh
shasum -a 256 ~/Downloads/HAT-<version>-mac-arm64.dmg
```

The result must match the line for that file in `SHA256SUMS.txt` in the same release, and the SHA-256 on the
Download page. If it doesn't match, don't open the file.

## Support

Use the support address on the HAT website.
