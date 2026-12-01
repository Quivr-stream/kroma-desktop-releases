# Kroma Desktop releases

Official binary-only releases for Kroma Desktop by Quivr.

Download the current version from [the latest release](https://github.com/Quivr-stream/kroma-desktop-releases/releases/latest).

Current packages are Windows x64 (unsigned installer), Linux x64 AppImage/DEB, and a locally installable Flatpak bundle. macOS is outside the current release scope. The Flatpak is not a Flathub store release; its local installation/update is manual.

Application source and the active build/publication pipeline remain private in `Quivr-stream/kroma-desktop`. This repository hosts downloads, checksums and matching third-party source archives. GitHub's automatic source ZIP/TAR files refer to this download repository, not the proprietary application source.

Windows 1.0.x installations can discover newer stable versions through Kroma's updater. Internal 2.4.x installations need a manual install of the public version because their version compares higher than 1.0.x. Linux AppImage in-place updates require a writable AppImage location; DEB packages can be installed with the system package manager.

Release artifacts are bound to a pinned source revision and platform build receipts. Successful builds do not establish runtime compatibility with every Linux distribution, desktop environment or audio device.
