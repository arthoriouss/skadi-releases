# SKADI releases

Public binaries and the update feed for **SKADI**, a phone, TV and desktop client for your own **Plex**, **Jellyfin** and **Emby** media servers.

> SKADI is an unofficial, third-party client. It is **not affiliated with, endorsed by or sponsored by** Plex Inc., Jellyfin or Emby. All product names are trademarks of their respective owners.

This repository only hosts releases (`appcast.xml` is the Windows update feed). The source code is not published here.

## Features

- **All your servers in one place:** Plex, Jellyfin and Emby, with a shared home page, search and libraries.
- **Live TV:** guide, favourite channels, pause and rewind (Windows, Linux, Android).
- **Discover:** browse the plex.tv catalogue, your watchlist and your friends' activity.
- **Trakt and MDBList:** scrobbling, history import and ratings. Trakt sign-in is limited to invited accounts for now.
- **Watch Together:** watch in sync with a room code (test service for now).
- **On phones:** touch player with picture-in-picture, offline downloads and Google Cast.

Features differ between platforms while SKADI is in beta.

## Platforms

| Platform | Status | Distribution |
| --- | --- | --- |
| Android phones and tablets | Beta, new | `.apk` |
| Android TV, Google TV | Beta | `.apk` |
| Fire TV | Beta | Amazon Live App Testing (by invitation) |
| LG webOS TV | Beta | `.ipk` (Developer Mode) |
| Windows x64 | Beta | Installer `.exe` with built-in updates, portable `.zip` |
| Linux x64 | Beta | `.deb`, `.rpm`, `.flatpak`, `.tar.gz` |

## Download

Open the [releases page](https://github.com/arthoriouss/skadi-releases/releases) and take the newest version.

| You are on | Download |
| --- | --- |
| Android phone or tablet (recommended) | `SKADI-<version>-android-phone-beta.apk` |
| Android TV, Google TV, or an older 32-bit Android device | `SKADI-<version>-android-tv-beta.apk` |
| LG webOS TV | `SKADI-<version>-webos.ipk` |
| Windows, normal install (recommended, updates itself) | `SKADI-Setup-<version>-windows-x64.exe` |
| Windows, no installer | `SKADI-<version>-windows-x64-portable.zip` |
| Debian, Ubuntu and derivatives | `SKADI-<version>-linux-amd64.deb` |
| Fedora and RPM-based distributions | `SKADI-<version>-linux-x86_64.rpm` |
| Any distribution with Flatpak | `SKADI-<version>-linux-x86_64.flatpak` |
| Any distribution, no package manager | `SKADI-<version>-linux-x64.tar.gz` |

The `*-manifest.json`, `release-index.json` and `appcast.xml` files are used by the release tooling and the updater; you do not need them.

### Verify your download

Each release includes `SHA256SUMS.txt`. Compare the hash of your file with the matching line.

Windows (PowerShell):

```powershell
Get-FileHash .\SKADI-Setup-<version>-windows-x64.exe -Algorithm SHA256
```

Linux:

```bash
sha256sum SKADI-<version>-linux-amd64.deb
# or check every file you downloaded next to SHA256SUMS.txt:
sha256sum --check --ignore-missing SHA256SUMS.txt
```

## Install

### Android phone or tablet

Android 7.0 or later.

1. Download the phone APK on the device and open it.
2. If Android asks, allow your browser or file manager to install unknown apps.
3. Confirm the installation. The app is called **SKADI Beta**.

To update, install the newer APK over the current one; your settings are kept. Android builds do not update themselves.

### Android TV and Google TV

Send the TV APK to the device with a file-transfer or downloader app, then open it. From a computer with `adb`:

```bash
adb connect <TV address>
adb install -r SKADI-<version>-android-tv-beta.apk
```

### LG webOS TV

The `.ipk` is not on the LG Content Store. Turn on [Developer Mode](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app) on the TV, then install the file with webOS Dev Manager, or with the LG command-line tools:

```bash
ares-install --device <device> SKADI-<version>-webos.ipk
```

### Windows

Run the installer, or unzip the portable archive and start SKADI from it. Installing a newer version over an existing one updates it in place.

Beta builds are **not code-signed**, so Windows SmartScreen will likely show "Windows protected your PC" the first time. Check the SHA-256 hash above, then click **More info** → **Run anyway**. Your browser may also warn about an uncommon download; choose **Keep**.

### Linux

- **Flatpak** (application id `com.skadi.client`):
  ```bash
  flatpak install ./SKADI-<version>-linux-x86_64.flatpak
  flatpak run com.skadi.client
  ```
  The bundle points to Flathub for the Freedesktop 25.08 runtime, so no manual remote setup should be needed. The Flatpak ships its own pinned mpv.
- **Debian / Ubuntu:** `sudo apt install ./SKADI-<version>-linux-amd64.deb` (installs to `/opt/skadi`, command `skadi`).
- **Fedora:** `sudo dnf install ./SKADI-<version>-linux-x86_64.rpm`
- **tar.gz:** extract it anywhere and run the `skadi` executable from the extracted folder.

The `.deb` and `.rpm` rely on the distribution's `libmpv` package.

## Reporting a bug

Use the report page, which works with or without a GitHub account: <https://arthoriouss.github.io/skadi-releases/report/>. Or open an issue directly with the form: <https://github.com/arthoriouss/skadi-releases/issues/new?template=bug.yml>. Please include your SKADI version, platform and OS version, and the server type (Plex, Jellyfin or Emby). Do not paste server URLs, tokens or passwords.

## Privacy

Crash reports and playback compatibility reports are **opt-in** and off by default; they are two separate choices. Reports are limited to technical data (for example device model, OS version, formats and codecs, playback outcome). Titles, server names and addresses, URLs, media paths, tokens, user names and e-mail addresses are not sent; free text is redacted before sending.

- Privacy policy: <https://arthoriouss.github.io/skadi-releases/privacy/>
- End-user license agreement (EULA): coming soon
