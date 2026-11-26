# Triforce AppImage Mirror

This repository provides a mirror of the official [Triforce](https://git.triforceproject.com/triforce/downloads/releases) AppImage releases.

Its purpose is to make Triforce AppImage releases easier to discover, download, and integrate with third-party AppImage update managers and software installers.

## Purpose

Some AppImage update managers and package installers rely on GitHub Releases to detect and retrieve the latest application versions.

This repository mirrors upstream Triforce AppImage releases on GitHub to improve compatibility with tools such as:

- **Shelly** – AppImage management and update tools.
- **CachyOS Package Installer** – for easier installation and update management on CachyOS.

## How it works

- Releases are periodically checked against the official Triforce release source.
- New x86_64 AppImage releases are mirrored to this repository.
- Each mirrored release includes the corresponding AppImage binary.
- GitHub Releases are used as a standardized distribution endpoint for compatible update managers.

The synchronization process is automated.

## Disclaimer

This is an **unofficial, community-maintained mirror**.

It is not affiliated with, endorsed by, or maintained by the Triforce developers.

Triforce remains the original author and owner of the software. All trademarks, project names, and associated rights belong to their respective owners.

For the original project, source code, documentation, and official releases, please visit:

**[Official Triforce Releases](https://git.triforceproject.com/triforce/downloads/releases)**

## Scope

This repository is intended solely to mirror Triforce AppImage binaries and make them more accessible to third-party distribution and update tools.

For issues related to the application itself, please refer to the official Triforce project.
