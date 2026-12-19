# Linux portability: experimental test plan

Linux support landed in v3.0.1 but has not been confirmed in live Steam/Millennium on Linux. Don't mark an entire distro "supported" just because a mock installer test passed.

## Targets to validate

- Ubuntu/Debian/Mint (glibc); Fedora/openSUSE (glibc); Arch/Manjaro (rolling glibc).
- Linux x86_64 on Alpine/musl is a downloader-binary packaging case, **not** necessarily a supported Steam/Millennium platform.
- NixOS may need yt-dlp via Nix rather than a generic standalone ELF executable due to its loader setup.
- Other CPU architectures and Flatpak/Snap Steam installations require separate compatibility analysis; don't assume official Millennium support.

## Smoke test steps per distro

Install the release asset `game-theme-song-fixed-vX.Y.Z.star` (or a locally built `dist/com.bamboofury.game-theme-song.star`) and record which one and its SHA-256.


1. Install native Steam and Millennium using officially supported setup. Log OS release, CPU arch, Steam/Millennium version, Wayland/X11, and whether the plugin launches.
2. Run `yt-dlp --version`, `ffmpeg -version`, and `deno --version` when available. Verify PATH as seen by Steam (GUI apps can have a different PATH than the terminal).
3. GTS Settings: verify status shows exact yt-dlp source, version, newest-stable availability, and clear message when GitHub API is blocked. Download installer should appear only when missing.
4. Search for theme, preview first 15 sec, compare A→B→A, Confirm custom track, cancel another, test direct YouTube URL and default fallback.
5. Exit/restart Steam and verify playback, volume overrides, custom/automatic downloads, backups, import/export, and cleanup. Confirm writable directories under `XDG_DATA_HOME` / `~/.local/share` where applicable.
6. Confirm game-page note is appropriately absent/present depending on Steam window/UI; Steam Linux may render different DOM. Big Picture note remains hidden, playback remains active.
7. Test spaces and punctuation in paths, non-ASCII game titles, permissions, read-only package installs, and network errors. Avoid `sudo` inside the plugin.

## Known structural risks

- Multiple command execution methods (`utils.exec`, shell) need careful quoting across cmd.exe/POSIX; don't assume changing one yt-dlp path fixes all workflows.
- FFmpeg is required for preview audio extraction; Deno (or another supported JS runtime) can be necessary for YouTube challenges.
- `AUDIO_DIR`, backups, XDG state and steamloopback URLs are distinct; assess installation on unusual Steam library paths.
- `yt-dlp -U` cannot update every distro-packaged install. Report package-manager guidance instead of silently replacing system binaries.

Record distro-specific results in this file (`docs/LINUX-TEST-MATRIX.md`) and provide screenshots/logs when one differs. Never mark Linux as fully tested from a Windows build alone.

## Results

| Distro / version | Steam + Millennium version | Display (X11/Wayland) | Asset + SHA-256 | Result | Notes |
|---|---|---|---|---|---|
| _none recorded yet_ | | | | | |
