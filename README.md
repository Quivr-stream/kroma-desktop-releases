# Kroma Desktop releases

Official [Kroma Desktop downloads](https://github.com/Quivr-stream/kroma-desktop-releases/releases/latest) by Quivr.

Kroma Desktop 2.0.2 uses Rust and GPUI. Install updates manually. When upgrading from 1.x, sign in again with Quivr. The 1.x update channel is separate.

- **Windows x64** — Extract the unsigned portable ZIP and run `kroma-desktop.exe`.
- **Linux x86_64** — Install the downloaded Flatpak bundle with Flathub configured for the GNOME 51 runtime. The application itself is distributed on GitHub.

```sh
flatpak install --user ./Kroma-Desktop-2.0.2-linux-flatpak-x64.flatpak
flatpak run stream.quivr.kroma-desktop
```

The previous installer, AppImage and DEB remain available in [v1.0.1](https://github.com/Quivr-stream/kroma-desktop-releases/releases/tag/v1.0.1).

Application source and the build workflow remain private in `Quivr-stream/kroma-desktop`. This repository hosts downloads, SHA-256 checksums, license notices and matching third-party source archives. GitHub's automatic source archives refer to this download repository.
