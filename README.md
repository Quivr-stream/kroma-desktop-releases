# Kroma Desktop releases

Official [Kroma Desktop downloads](https://github.com/Quivr-stream/kroma-desktop-releases/releases/latest) by Quivr.

Kroma Desktop 2.0.10 uses Rust and GPUI. Choose System, Light or Dark under Settings → Desktop → Appearance. The installed Windows app checks for updates on launch. Portable updates are manual. Linux updates use the signed Flatpak repository. When upgrading from 1.x, sign in again with Quivr. The 1.x update channel is separate.

Twitch and Kick redemptions are highlighted in live chat. Fulfill or reject a pending redemption with one click in chat or in the queue. Rejecting refunds the points immediately. Platform permissions apply. Twitch limits API management to the app that created the reward.

- **Windows x64 Setup** — Exit Kroma in the tray before running `Kroma-Desktop-2.0.10-windows-x64-setup.exe`. On first install, choose an empty private folder. Setup moves existing 2.x settings and session files into the Data subfolder after verifying the copies. Start Kroma from the Start menu afterward. Updates keep this location. The app checks GitHub on launch. Click the update banner to verify and install a newer version. Updates retain your session and settings. The .sig file is for in-app verification. Windows may warn because the installer has no Authenticode certificate.
- **Uninstall** — Windows Settings → Apps → Kroma Desktop removes the installed files and local data, including the session, sent history and preferences in the Data subfolder. Your account, online data, other programs and separately downloaded files remain.
- **Windows x64 portable** — Extract the ZIP and run `kroma-desktop.exe`. Portable builds continue to use the roaming profile separately from installed builds.
- **Linux x86_64** — Open the [Flatpak reference](https://quivr-stream.github.io/kroma-desktop-releases/Kroma-Desktop.flatpakref) to install from the signed repository. Flathub provides the GNOME 51 runtime. Enable automatic updates in the software manager or run `flatpak update --user`. For bundles installed before 2.0.6 follow the [one-time migration](https://github.com/Quivr-stream/kroma-desktop-releases/releases/tag/v2.0.6).

```sh
flatpak install --user https://quivr-stream.github.io/kroma-desktop-releases/Kroma-Desktop.flatpakref
flatpak run stream.quivr.kroma-desktop
```

The previous installer, AppImage and DEB remain available in [v1.0.1](https://github.com/Quivr-stream/kroma-desktop-releases/releases/tag/v1.0.1).

Application source and the build workflow remain private in `Quivr-stream/kroma-desktop`. This repository hosts downloads, SHA-256 checksums, license notices and matching third-party source archives. GitHub's automatic source archives refer to this download repository.
