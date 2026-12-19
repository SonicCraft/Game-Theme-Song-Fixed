# Game Theme Song (Fixed)

A fork of [BambooFury/Game-Theme-Song](https://github.com/BambooFury/Game-Theme-Song), modified for use with Steam Millennium.

_**Disclaimer: I don't know how to make a plugin for millennium. I just had a free trial with ChatGPT and some time to burn. What I know is that it works. If you don't like AI, oh well.**_

**Current version: v3.0.1**. Based on original upstream v2.2.0.

## Features

- Shows the game-theme manager button in desktop Steam only. Big Picture background playback remains available. - This is the reason I made this fork, the original's button didn't show up ever.
- Automatically discovers game themes using YouTube; prioritizes soundtrack matches, including main themes and main-menu tracks. - I gutted the previous search logic in favor of YouTube for more accurate search results.
- Lets you search YouTube manually, listen to 15-second local previews, then confirm the full download.
- Assigns confirmed results as custom themes, alongside local files and pasted YouTube links.
- Manages downloaded and custom themes together, including per-game deletion and a confirmed bulk-clear operation. - I merged the two previous menus that handled these.
- Supports global and per-game playback volume, looping, length limits, fades, and a default fallback theme. - Added per game volume control and a more fine tuned audio fade slider.


- Clearer YouTube download diagnostics and updater controls in Settings.
- Experimental Linux compatibility for theme discovery, previews, downloads, and data paths.

## Requirements

- Steam on Windows, or native Steam on a supported Linux distribution, with [Millennium](https://steambrew.app/). Linux support is experimental.
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) for YouTube search and downloads.
- [FFmpeg](https://ffmpeg.org/) for 15-second audio previews and conversion.
- A supported JavaScript runtime (Deno recommended) for reliable YouTube extraction.
- Node.js and npm **only to build from source**.

Settings includes yt-dlp status, version/update checks, and an install button if yt-dlp is missing. Ensure yt-dlp and FFmpeg are accessible to the plugin; restart Steam after updating dependencies. On Linux, package-manager installations of yt-dlp may require updates through the distribution package manager. Linux functionality still needs live testing.

## Build from source

```powershell
npm install
npm run version:check
New-Item -ItemType Directory -Force -Path dist | Out-Null   # Linux/macOS: mkdir -p dist
npm run build
```

`npm run build` fails if `dist/` does not exist. The resulting `dist/com.bamboofury.game-theme-song.star` is the same kind of package published on the Releases page as `game-theme-song-fixed-vX.Y.Z.star`; a local rebuild is not byte-identical to a published release. Install it as a Millennium plugin and fully restart Steam. Keep a backup of your existing `.star` and local music before upgrading.

## Installing a release

Download `game-theme-song-fixed-vX.Y.Z.star` from the [Releases](https://github.com/SonicCraft/Game-Theme-Song-Fixed/releases) page, install it through Millennium, and fully restart Steam. The plugin ID stays `com.bamboofury.game-theme-song`, so it replaces the existing install. Back up your existing `.star` and music data first.

## Versioning

The release version uses `MAJOR.MINOR.PATCH`; current version is `3.0.1`.

## Developer documentation

See [`CLAUDE.md`](CLAUDE.md), [`docs/PROJECT-KNOWLEDGE.md`](docs/PROJECT-KNOWLEDGE.md) and [`docs/LINUX-TEST-MATRIX.md`](docs/LINUX-TEST-MATRIX.md).

## Credits and license

Original plugin by **BambooFury**. Fork improvements and maintenance by **SonicCraft**. Licensed under the existing MIT license; see [LICENSE](LICENSE). Not affiliated with Valve, Steam, Millennium, YouTube or yt-dlp.
