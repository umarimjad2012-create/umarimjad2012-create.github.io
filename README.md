# UmarTV Cinema

**UmarTV Cinema is a desktop media library and video player for your personal movie collection.**

This repository contains the UmarTV Cinema project website, documentation, privacy information and links to downloadable application releases. The application is designed to help you organise and watch videos stored on your computer, remember playback progress and use optional online services.

**Useful links:** [Project website](https://umarimjad2012-create.github.io/) · [Latest downloads](https://github.com/umarimjad2012-create/umarimjad2012-create.github.io/releases/latest) · [All releases](https://github.com/umarimjad2012-create/umarimjad2012-create.github.io/releases) · [Privacy policy](privacy.html) · [Chromebook guide](docs/CHROMEBOOK_INSTALLATION.md)

---

## About the project

UmarTV Cinema aims to provide a convenient place to manage and watch your own video library. It is an independent desktop application project, with releases and supporting information published through this GitHub repository.

## Application features

Depending on the release and your configuration, UmarTV Cinema includes:

- **Local video library** — browse video files from folders on your computer.
- **Video playback** — play common video formats, subject to available codecs and system support.
- **Playback progress** — save your position and continue watching later.
- **Movie information and artwork** — optional title matching and poster/backdrop information through supported metadata services.
- **Subtitle tools** — optional AI-assisted subtitle generation.
- **Video enhancement** — optional video upscaling tools, where supported by your hardware and installed components.
- **Audio tools** — optional audio enhancement features.
- **Cloud storage integration** — optional Google Drive and Microsoft OneDrive features, depending on account setup and the release.
- **Software update checks** — check for new versions through GitHub Releases.

Not every feature is available on every operating system or in every release. Some features need an internet connection, API credentials, compatible hardware or extra dependencies.

## Downloads

Get the application from the **[GitHub Releases page](https://github.com/umarimjad2012-create/umarimjad2012-create.github.io/releases)**.

Each release contains its own version number, installation files, checksums (where provided) and release-specific notes. Always read the notes for the version you are downloading and use the correct package for your operating system.

Common package types may include:

- Windows installer (`.exe`)
- Debian / Ubuntu package (`.deb`)
- Linux archive (`.tar.gz`)
- Checksum file (`SHA256SUMS.txt`)

The exact files and supported platforms can change between releases.

## Installation guides

- **Windows:** download the Windows installer from the relevant GitHub Release and follow the setup instructions.
- **Debian / Ubuntu:** download the `.deb` package for your release and follow the instructions supplied with that release.
- **Other Linux systems:** check the release notes and included installation files for compatibility and setup steps.
- **Chromebook / ChromeOS:** see the [Chromebook installation guide](docs/CHROMEBOOK_INSTALLATION.md). ChromeOS Linux support depends on the Chromebook model and its Linux environment.

## Optional services and requirements

Some application features rely on third-party services or additional software:

- **Movie metadata and artwork:** availability may depend on supported metadata providers and API configuration.
- **Google Drive and Microsoft OneDrive:** require the relevant account sign-in and configuration. Microsoft sign-in requires an Entra application registration. Do not put client secrets, access tokens or other credentials in this public repository.
- **AI and video enhancement:** may require an internet connection, extra model downloads and compatible hardware.
- **Software updates:** updates are distributed through the GitHub Releases page.

Third-party services have their own terms, availability and privacy practices.

## Privacy

UmarTV Cinema is intended for playing videos stored on your device. Some optional features may communicate with external services, for example to look up movie information or to use cloud storage. The information shared depends on the features you choose to use.

Read the repository's [Privacy Policy](privacy.html) for more information. Review it alongside the privacy information for any third-party service you connect.

## Repository contents

This repository contains the public-facing project website and supporting resources, including:

- `index.html` — project homepage.
- `privacy.html` — privacy policy.
- `styles.css` — website styling.
- `UmarTV.png` — project logo.
- `docs/` — installation and support documentation.
- **GitHub Releases** — downloadable application packages and release notes.

The complete application source code is not necessarily included in this website repository. Check the project's release assets and linked source locations for the files available for each version.

## Website hosting

The website is designed to be hosted using GitHub Pages. To enable it, open **Settings → Pages**, choose **Deploy from a branch**, select the `main` branch and `/(root)`, then save.

## Disclaimer

UmarTV Cinema is an independent project and is not affiliated with or endorsed by Microsoft, Google, IMDb, TMDb, Qt, Real-ESRGAN or other third-party services and products. Their names are used only to describe optional compatibility or integrations. Features and platform support may change between releases.

---

For downloads, updates and version-specific instructions, visit [GitHub Releases](https://github.com/umarimjad2012-create/umarimjad2012-create.github.io/releases).
