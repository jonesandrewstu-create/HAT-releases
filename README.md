# HAT for Windows: releases

This repository only holds HAT's Windows installers, their SHA-256 checksums and release notes. HAT's source code is
private and isn't here.

## Download

Get HAT from the HAT website's Download page: https://hat.hat-backend.workers.dev/download. It links to the latest
approved release here.

## The beta isn't code-signed yet

Windows may show "Windows protected your PC", and the installer's publisher shows as "Unknown publisher". That notice
appears for apps that aren't code-signed; it isn't a virus alert. Never turn off Windows security to install HAT.
Check the file instead.

## Check your download

Open PowerShell in the folder with the download and run:

```powershell
Get-FileHash .\HAT-Setup-<version>.exe -Algorithm SHA256
```

The result must match the line for that file in `SHA256SUMS.txt` in the same release, and the SHA-256 on the
Download page. If it doesn't match, don't run the file.

## Support

Use the support address on the HAT website.
