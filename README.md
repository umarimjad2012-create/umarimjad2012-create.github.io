# UmarTV Cinema

**A desktop movie library and player for your personal video collection.**

UmarTV Cinema helps you organise and watch videos stored on your computer, keep track of where you stopped, and optionally connect cloud storage and movie metadata services.

[Download the latest release](https://github.com/umarimjad2012-create/umarimjad2012-create.github.io/releases/latest) · [Privacy policy](privacy.html) · [Chromebook installation guide](docs/CHROMEBOOK_INSTALLATION.md)

---

## Features

- **Local movie library** — scan a selected folder for supported video files and browse your collection.
- **Video playback** — play common formats including MP4, MKV, MOV, AVI, WebM, M4V, TS, MPEG and MPG, depending on available codecs.
- **Playback progress** — save playback positions and resume watching later.
- **Movie information and artwork** — match titles with IMDb and retrieve poster/backdrop artwork using TMDb when configured; Wikipedia film-page matches can be used as a fallback.
- **AI subtitles** — optional AI-assisted subtitle generation.
- **Video enhancement** — create a separate 2× upscaled video using the Real-ESRGAN engine. The original file is not replaced.
- **Audio enhancement** — optional audio enhancement tools are included in the application.
- **Cloud features** — connect Google Drive or Microsoft OneDrive to browse and transfer selected movie files, and sync playback positions where supported. Connect one cloud provider at a time.
- **Software updates** — check GitHub Releases for updates and ask before downloading or installing them.
- **Account-based playback profiles** — keep playback progress associated with the connected account, with an option to import guest progress.

Some features require an internet connection, API configuration, compatible hardware, or additional downloads. See the notes below.

## Downloads

Download installers from **[GitHub Releases](https://github.com/umarimjad2012-create/umarimjad2012-create.github.io/releases/latest)**.

The 2027.9 release assets include:

| Platform / package | File |
| --- | --- |
| Windows 64-bit | `UmarTV-Cinema-Setup-2027.9.exe` |
| Debian / Ubuntu | `UmarTV-Cinema_2027.9_all.deb` |
| Other compatible Linux systems | `UmarTV-Cinema-Linux.tar.gz` |
| Checksums | `SHA256SUMS.txt` |

Check the release page for the actual files and any release-specific instructions. Verify downloaded packages against `SHA256SUMS.txt` before installing.

### Windows

1. Download the Windows setup file from Releases.
2. Run the installer and follow the setup prompts.
3. The installer may display a Windows publisher warning because the build is unsigned. Do not disable Windows security protections; only proceed if you trust the source and have verified the download.

### Debian / Ubuntu Linux

Download the `.deb` package, open a terminal in its download folder, and install it with:

```bash
sudo apt install ./UmarTV-Cinema_2027.9_all.deb
```

### Other compatible Linux systems

Download and extract `UmarTV-Cinema-Linux.tar.gz`, then run the included installer script from the extracted directory:

```bash
sh install-linux.sh
```

Linux requirements: x86-64 systems need glibc 2.28 or newer; ARM64 systems need glibc 2.39 or newer. 32-bit and musl-based systems are not supported by the packaged build.

### Chromebook / ChromeOS

Enable the Linux development environment in ChromeOS, move the downloaded Debian package into **Linux files**, then follow the dedicated [Chromebook installation guide](docs/CHROMEBOOK_INSTALLATION.md).

Linux hardware and Chromebook compatibility still need broader testing.

## First launch and optional setup

- **Internet:** the first launch may download Qt / PySide6 components required by the application.
- **TMDb artwork:** add a TMDb API key in Settings to enable automatic matched posters and backdrops. TMDb use is subject to its terms and attribution requirements; UmarTV Cinema is not endorsed or certified by TMDb.
- **Microsoft OneDrive:** Microsoft sign-in requires an Entra application registration and an Application (client) ID. The app uses public-client authentication with PKCE; no client secret should be bundled. Live Microsoft sign-in and OneDrive operations still require testing.
- **AI video enhancement:** requires a compatible 64-bit Intel/AMD Windows or Linux system and a working Vulkan-compatible graphics driver. Processing can take a long time. Enhanced output is saved separately and is limited to 3 GB.
- **Cloud storage:** connect one cloud provider at a time. Availability depends on account configuration and the provider's service.

## Updates

UmarTV Cinema checks public GitHub Releases at startup and periodically while running. It asks before downloading or installing an update. Downloads are checked using SHA-256 digests before installation. You can also check manually in **Settings → Software updates**.

## Privacy

Your video files are played locally and are not uploaded for movie-title or poster lookups. For metadata lookup, the cleaned movie title and detected filename year may be sent to the selected lookup service. Cloud features transfer only the files or playback data you choose to sync. No personal account tokens are included in the installers.

Read the full [Privacy Policy](privacy.html) for more information.

## Documentation

- [Chromebook installation guide](docs/CHROMEBOOK_INSTALLATION.md)
- [Privacy policy](privacy.html)
- [GitHub Releases and downloads](https://github.com/umarimjad2012-create/umarimjad2012-create.github.io/releases)

## Website

This repository also contains the UmarTV Cinema website, hosted with GitHub Pages:

- `index.html` — homepage
- `privacy.html` — privacy policy
- `styles.css` — website styles
- `UmarTV.png` — app logo

To publish with GitHub Pages, open **Settings → Pages**, choose **Deploy from a branch**, select the `main` branch and `/(root)`, then save.

## Disclaimer

UmarTV Cinema is an independent project. Product names and services such as Microsoft, Google Drive, IMDb, TMDb, Qt and Real-ESRGAN belong to their respective owners. Their mention does not imply endorsement.

---

**Current packaged version:** 2027.9
