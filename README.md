<div align="center">

<a href="https://dlhub.cc">
  <img src="screenshots/logo.png" alt="DLHub.cc Logo" width="180">
</a>

# DLHub Downloader

**A free download manager for Windows and Android**

Resumes broken downloads · Works on slow connections · No account, no ads in the app

<p>

<a href="https://github.com/sizzlingkenny/DLHub.cc/releases/latest/download/DLHubDownloader.exe">
<img src="https://img.shields.io/badge/⬇_Download-Windows-success?style=for-the-badge">
</a>

<a href="https://github.com/sizzlingkenny/DLHub.cc/releases/latest/download/DLHubDownloaderAndroid.apk">
<img src="https://img.shields.io/badge/⬇_Download-Android-green?style=for-the-badge">
</a>

<a href="https://dlhub.cc">
<img src="https://img.shields.io/badge/🌐_Visit-DLHub.cc-2ea44f?style=for-the-badge">
</a>

</p>

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Android-blue)
![Price](https://img.shields.io/badge/Price-Free-success)
![Status](https://img.shields.io/badge/Maintained-Yes-brightgreen)

</div>

---

## What it does

Your browser opens one connection per file and keeps almost nothing when that connection dies. Lose Wi-Fi at 90% and you start again from zero.

DLHub splits each file across several connections and writes progress to disk as it goes. A dropped connection, a sleeping laptop or a full restart costs you seconds instead of the whole transfer. On a large file over an unstable line, that is often the difference between finishing and never finishing.

- **Resume broken downloads** — continues from the last completed segment, not from the start
- **Several connections at once** — faster than a browser on the same line
- **A queue that survives reboots**
- **No size limit and no speed throttling**
- **No account, no email, no subscription**
- **No advertising on the download or progress screens**

---

## Download

| Platform | File | Size |
|---|---|---:|
| 🖥 Windows | [DLHubDownloader.exe](https://github.com/sizzlingkenny/DLHub.cc/releases/latest/download/DLHubDownloader.exe) | 73.7 MB |
| 🪟 Windows portable | [DLHubDownloaderWindows.zip](https://github.com/sizzlingkenny/DLHub.cc/releases/latest/download/DLHubDownloaderWindows.zip) | 68.2 MB |
| 📱 Android | [DLHubDownloaderAndroid.apk](https://github.com/sizzlingkenny/DLHub.cc/releases/latest/download/DLHubDownloaderAndroid.apk) | 6.24 MB |

### Requirements

- **Windows** — Windows 10 or 11, 64-bit. No separate runtime to install.
- **Android** — Android 6.0 (Marshmallow) or newer, ARM or ARM64.

---

## Verify your download

DLHub is **not code-signed**, so Windows shows an "Unknown publisher" warning. That warning is about the absence of a certificate, not about anything detected in the file — but you should treat any unsigned installer with appropriate caution, from us or anyone else.

You don't have to take our word for it. Check what you downloaded against these hashes before running it.

**SHA-256**

```
DLHubDownloader.exe
01ac19546a8aeb0bbb5eb4e26fed6fee83ebc578a81c6cd8cdffb5543229e194

DLHubDownloaderAndroid.apk
78a2eb454de2aeab170eb7448abd1dd65a6be6a6c2a5e0926436242bd3df27b7

DLHubDownloaderWindows.zip
e90e2fe24c5193423fa4afe7d2d537c0281a249157c231ad188c06daa5616b66
```

**How to check**

```powershell
# Windows (PowerShell, in your Downloads folder)
Get-FileHash .\DLHubDownloader.exe
```

```bash
# Android / Linux / macOS
sha256sum DLHubDownloaderAndroid.apk
```

If a hash does not match, the file did not come from us. Delete it and download again from a link on this page.

---

## Android install guide

Android warns about any app installed outside the Play Store. That is expected here and is not a sign anything is wrong.

1. Download the APK
2. Open it from your browser or Downloads folder
3. If Android says *"your phone is not allowed to install unknown apps from this source"* → **Settings → Allow from this source**
4. If Play Protect says *"blocked this app"* → **More details → Install anyway**
5. Wait for it to finish, then tap **Open**

<p align="center">
<img src="screenshots/dlhubapk1.jpeg" width="230">
<img src="screenshots/dlhubapk2.jpeg" width="230">
</p>

<p align="center">
<img src="screenshots/dlhubapk3.jpeg" width="230">
<img src="screenshots/dlhubapk4.jpeg" width="230">
</p>

> **Why isn't it on Google Play?**
> Google Play does not accept general-purpose download managers of this kind, so the APK is distributed directly. You only need to allow unknown sources once.

---

## Windows app

<p align="center">
<img src="screenshots/dlhub1.png" width="430">
<img src="screenshots/dlhub2.png" width="430">
</p>

<p align="center">
<img src="screenshots/dlhub3.png" width="430">
<img src="screenshots/dlhub4.png" width="430">
</p>

---

## Frequently asked

**Is it free?**
Yes. No paid tier, no trial limit, no account, no email address.

**Does it limit download speed?**
No. It uses as much of your available bandwidth as the source will give it.

**Why is the Windows download so large?**
It bundles everything it needs, so there is nothing to install separately. The Android build is 6 MB because Android already provides most of that.

**What data does the app send?**
Anonymous usage and health information so we can see whether downloads are succeeding: platform, OS version, app version, country, and counts of download attempts and successes. It does not collect your name, email, contacts, messages, or the contents of any file you download.

**What permissions does it need?**
Storage, to write your files. Network, to transfer them. On Android, notifications so background progress can be shown. Nothing else.

---

## Where to download from

Only these two places:

- **https://dlhub.cc**
- **https://github.com/sizzlingkenny/DLHub.cc/releases**

Copies hosted anywhere else are not ours and we cannot vouch for them.

---

## Support

Found a bug or have a feature request? [Open an issue](https://github.com/sizzlingkenny/DLHub.cc/issues) and we'll look into it.

---

## License

Copyright © DLHub.cc — All rights reserved.

DLHub is a download manager. It does not host, index or supply any media.

---

<div align="center">

**[dlhub.cc](https://dlhub.cc)**

</div>
