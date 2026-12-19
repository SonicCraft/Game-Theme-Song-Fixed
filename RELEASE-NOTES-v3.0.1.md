# Game Theme Song Fixed v3.0.1

This release improves YouTube downloader troubleshooting and adds preliminary cross-platform support while retaining the existing theme-management and playback features from v3.0.0.

## Changes

- **Clearer YouTube errors:** Distinguishes extractor/challenge failures, restricted or unavailable videos, connectivity and rate-limit problems, missing formats/FFmpeg, and local file or permission problems where the downloader provides enough detail.
- **yt-dlp manager in Settings:** Shows the executable version and whether the plugin uses the system PATH or its own data folder; checks the latest stable release, offers **Update yt-dlp**, and shows **Download yt-dlp** when the executable is unavailable.
- **Verified installer:** Downloads the appropriate official Windows or supported Linux x86_64 yt-dlp executable, with integrity and version checks.
- **More robust version checking:** Falls back when the primary GitHub API request fails; an unavailable check is reported as unknown rather than incorrectly showing "up to date".
- **Linux compatibility (experimental):** Adds Linux-aware paths, execution, theme downloads/previews, and yt-dlp management for supported native Steam/Millennium installations. Windows behavior remains supported. Linux has not yet been live-tested in Steam.
- **Soundtrack page fix:** Prevents the music-note entry point from appearing on Steam Soundtrack library pages.
- **Build fixes:** Addresses the updater-response TypeScript parse error. When building from source, create the `dist/` output directory before running `npm run build`; Starlight does not create it.

## Requirements

Steam + Millennium. YouTube downloading requires `yt-dlp`; 15-second previews require FFmpeg. A supported JavaScript runtime such as Deno may be required for current YouTube extraction. For Linux, use a native Steam/Millennium installation supported by Millennium; Flatpak/Snap Steam and ARM distributions are not officially supported by Millennium at the time of this release.

## Installation

Download `game-theme-song-fixed-v3.0.1.star` from this release, install through Millennium, and restart Steam. Keep a backup of your existing plugin and music data when upgrading. The package identifier remains `com.bamboofury.game-theme-song`.

## Known limitations

Linux support is **experimental**. The Windows build was reported successful by the maintainer, but testing on specific Linux distributions is still pending. yt-dlp update behavior can vary for package-managed installations; use your distribution's package manager if necessary.

Based on the original [BambooFury/Game-Theme-Song](https://github.com/BambooFury/Game-Theme-Song) (MIT). Fork maintained by SonicCraft.
