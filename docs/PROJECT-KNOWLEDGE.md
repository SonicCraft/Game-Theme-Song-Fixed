# Game Theme Song Fixed — Project Context (historical reference)

These notes were assembled for the v3.0.1 release and moved into `docs/` on 2026-12-19, with references corrected against the repository at `main` = `v3.0.1` (`e2717098a03a`). Treat the live GitHub repository as authoritative if later code differs. Do not treat any Linux implementation as live-tested unless its results have been supplied.


---

## Project history

# Project history, decisions, and user intent

## Why this fork exists

The owner maintains `SonicCraft/Game-Theme-Song-Fixed`, based on BambooFury's `Game-Theme-Song` v2.2.0 (MIT), for **Steam Millennium**. The original game-page music-note button was unreliable/missing in the user's Steam setup. The fork makes the integration work and significantly overhauls theme finding and management.

## Stable public milestones

- **v3.0.0 — published November 4, 2026**: first fork release. Main differences include YouTube-based automatic/manual search instead of the original multiple providers, 15-second candidate previews, confirm-to-download, direct-link assignment, unified theme library, game-specific volume, improved fades, and a desktop Steam music-note button that focuses the manager. Basic playback and many UI features remain inherited from upstream.
- **v3.0.1 — published December 19, 2026**: downloader failure diagnostics, yt-dlp version/update/install UI, newest-stable check with GitHub fallback, Soundtrack note exclusion, and experimental Linux-compatible downloads/preview/paths. Windows test build was successfully compiled by the user. Live Linux Steam functionality is not yet verified.
- Public source: https://github.com/SonicCraft/Game-Theme-Song-Fixed
- Release: https://github.com/SonicCraft/Game-Theme-Song-Fixed/releases/tag/v3.0.1
- Plugin ID (unchanged): `com.bamboofury.game-theme-song`.

## Feature decisions to preserve

- Theme discovery: YouTube-only in the fork; prioritize game name and main-menu/main-theme matches for **automatic** discovery. A **manual** query should not require game-title matches. Neither a search preview nor a search request commits a replacement; user confirms.
- Local preview: A → B → A reuses the clip downloaded for A. Preview cache is session-scoped and bounded (16 per game); discard on successful selection/close/cancel/game change, clean orphan files at startup, and never confuse previews with permanent tracks.
- Custom theme sources: user-uploaded audio, confirmed manual YouTube result, direct YouTube URL; unified Manage Theme Songs. Explicit 'Nothing' per game; can restore prior behavior.
- Volume: global and optional per-game override, 0% must remain a legitimate mute, debounce saves but flush pending on window close.
- Playback: native Steam game-page background music, looping/length limits, fine fade controls, fallback track, sound-off behavior on launch as configured, no extra music-note button in Big Picture.
- UI: reuse existing popup, tabs, component styles, and actions. Do not add redundant toggles, lock search into headers, or change a familiar workflow without need.
- Data: cached automatic tracks, per-game custom songs, persistent backups, recovery on crash, import/export; never trash or re-download existing music to fix a UI issue.

## Notable fixes and learning

- v3.0.0 audited nine resource/reliability areas: abandoned preview files, search/download scratch cleanup, bounded YouTube sessions, desktop note polling, Steam window observer lifecycle, backup deduplication while preserving recovery, crash-resilient preview cleanup, volume-save flushing, chunked copy/disposed timers.
- A preview-cache expansion triggered `main function has more than 200 local variables` when Lua compiled; the fix scoped new local helpers. Keep this ceiling in mind on every backend addition.
- New previews originally deleted too early and redownloaded A when comparing A → B → A; the final cache lives through the picker session.
- A music-note displayed on Steam Soundtrack pages because Soundtracks also use `/library/app/<AppID>`; the fix checks Steam Music app type `8192` and handles both the DOM injection and native React hook.
- A YouTube trailer (`https://www.youtube.com/watch?v=OWDcn7hl16A`) failed with old yt-dlp `2026.10.26` due to the JS challenge; updating to `2026.12.12` fixed it without changing GTS assignment logic. This drove improved actionable diagnostics and an in-Settings updater/installer.
- Version verification needed explicit `latest_status` values; a missing response from GitHub must not be presented as "up to date". GitHub API may fail in Millennium despite YouTube working; curl/page fallback was added.
- Linux: user intends to switch from Windows and wants support across distributions. Linux support was added experimentally; test against native Steam/Millennium before claiming verified compatibility.
- Build-package regressions encountered in pre-release: missing `git.exe` prerequisite in Windows kit, unescaped apostrophe in TypeScript updater string, and Starlight failing when `dist/` didn't exist. A direct-source No-Git builder was used and the output directory was created manually (the repository's `npm run build` still does **not** create `dist/`), and the user reported the final Windows build worked. In Claude Code, build **the full generated source** and inspect logs, not just patch syntax.

## Preferences for collaboration

- Keep changes minimal, cumulative, and consistent with the established UI and working behavior; be skeptical of wholesale refactors.
- User prefers actual working patches plus concrete build/test instructions over generic design talk. Preserve released versions and changelog/history. No unrequested code pushes/releases.
- Windows is the last user-tested platform; Linux is a planned move and should have a clear, repeatable smoke-test matrix.
- Do not claim "tested in Steam" when only mocked tests or compilation passed.


---

## Known regressions

# Release invariants / regression protection

This is a checklist for future Claude Code development. Check source and actual behavior before changing an item.

1. **Plugin identity / upgrade:** Keep plugin ID `com.bamboofury.game-theme-song`. Existing installed versions/data and saved themes should continue to work after updates; do not alter storage locations without a tested migration.
2. **Desktop music note:** Present on ordinary Steam game-page header bars (including compact UI when applicable), not on Steam Soundtrack pages (Music app type 8192), and not in Big Picture. Both DOM-injection code (`GamePageMusicNote.ts`) and React native hook (`MusicButtonHook.tsx`) need the guard. Do not accidentally double insert or leak observers.
3. **Big Picture:** Button excluded, **theme playback still works**.
4. **Preview cache:** A→B→A reuses prior clip. Cache <=16 per game, no premature cleanup on selection, preserve preview on failed Confirm for retry; clear on successful Confirm, Cancel/Close, manager close/game change. Startup removes orphaned clips safely; never sweep unrelated audio.
5. **Manual assignment:** Manual result confirmation and pasted YouTube URLs are distinct paths. Confirmed selection is stored as **custom**, not automatic. Failed writes restore old song and metadata; never overwrite pre-existing backups irresponsibly.
6. **Downloader:** Prefer data-folder yt-dlp over PATH. Show source/version and GitHub newest-stable availability; missing/unknown updates are not falsely considered up-to-date. Install official binary only with integrity/version checks and safe executable handling. On Linux, prefer native/package manager where needed; don't assume `yt-dlp -U` works for package-managed installs.
7. **Error reporting:** Use categorized backend errors and `youtubeDiagnostics.ts` mapping; distinguish JS challenge, login/private/unavailable, 403/429, connectivity, missing formats, FFmpeg, disk and permissions. Avoid blanket `download_failed` when diagnostics exist.
8. **Storage:** Automatic, custom, fallback, and preview caches use distinct lifecycles. Never delete user-selected themes or playback backups in preview cleanup or after a failed download. Maintain resume/restore from cache indexes and `.previous` safety.
9. **Audio:** Fade and duration controls; loop; per-game override and mute 0%; persistence; stop on game launch/focus behavior. No unexpected autoplay during preview; restore background music on cancel.
10. **Windows:** Do not break proven Windows behavior while developing Linux; consider cmd.exe quoting versus POSIX sh; test spaces, punctuation, Windows `%`/`!` in paths and Linux `~`/XDG locations.
11. **Lua compile:** Never exceed ~200 active locals in backend's top-level chunk; prefer scoped blocks to isolate helpers.
12. **Build:** After modifying TS/Lua, run full Starlight pack; `dist/` directory must exist. Do not equate passing isolated syntax tests with successful `.star` build or live Steam behavior.
13. **Publishing:** Never overwrite a tested, released `.star` with a different unverified rebuild. Check SHA256, metadata, git tag, version sync, changelog, licensing, and CI artifacts. Two release-related GitHub Actions workflows can overlap.

### Minimum targeted regression walk-through in Steam

- Open regular game and separate Soundtrack; inspect desktop note placement. Toggle Big Picture (playback yes, note no).
- Automatic YouTube theme resolution; manually search/preview A→B→A; Confirm vs Cancel vs Close, then restart Steam and recheck orphan cleanup.
- Paste the previously known trailer URL as a custom theme, and verify replay, persistence, download stats and backup after restart.
- Set a custom local file; replace it; simulate a failed replacement safely, verify rollback.
- Set per-game volume to 0% and a nonzero value; change games, close/open manager, restart Steam.
- Check yt-dlp status/install/update, latest status and error categories including offline GitHub.
- Confirm the library's saved Search/Custom/Automatic/Fallback audio and export/import remain intact.


---

## Architecture

# Architecture and code map (v3.0.1)

## Runtime layers

- **Steam/Millennium and Starlight**: packaging/extension hooks. Main entry `frontend/index.tsx` registers runtime components, playback watchers and Game Page Music Note; dismount cleans them up.
- **Frontend UI**: React/TypeScript; `frontend/core/MainPopup.tsx` contains Now Playing and Settings tabs, theme selection, 15-second previews, and yt-dlp controls; `frontend/settings/LibraryModal.tsx` displays managed library; `frontend/settings/library.ts` handles Steam app listing, installed/ready-to-play/hidden filters, audio uploads and card metadata. `frontend/core/MusicButtonHook.tsx` integrates native Steam action bar.
- **Steam page detection & lifecycle**: `frontend/core/GamePageMusicNote.ts` watches desktop Steam windows/DOM, synchronizes native music-note buttons, rejects Soundtrack types and Big Picture, and cleans up observers/timers. Do not disable its duplicate-hook guards. `frontend/core/ManagerWindows.tsx` and `frontend/settings/managerPopups.ts` manage manager windows.
- **Audio runtime**: `frontend/core/engine.ts` handles game-page detection, theme playback, HTMLAudioElement, fades/looping, global and per-AppID volume overrides, launch/stop and focus behavior, current game context and theme refresh. `frontend/core/NowPlaying.tsx` handles current-track presentation.
- **Bridge**: `frontend/core/api.ts` declares typed Millennium `ffi` bindings; functions must match backend `---@ffi` exports exactly. Backends usually return JSON strings that callers parse.
- **Lua backend**: `backend/main.lua` owns storage, YouTube search/ranking, yt-dlp invoking, 15-second preview cache, manual and automatic downloads, rollback/backups, default/custom music, version checks/update/install, data import/export and persistence. `backend/json.lua` supports JSON. Many backend functions are intentionally scoped to avoid Lua's 200-active-local limit.
- **Diagnostics**: `frontend/core/youtubeDiagnostics.ts` maps known backend codes to actionable UI errors. Keep new codes consistent across Lua and TypeScript.

## Important backend entry points

| Frontend action | Lua export | Path |
|---|---|---|
| Resolve music automatically | `get_theme_audio` | search → ranking → download → cache/index → playback URL |
| Search for candidate themes | `youtube_v20_search` | manual search bypasses automatic match requirement |
| Preview candidate | `youtube_v20_preview` | temporary first ~15 s audio, in-session cache |
| Confirm candidate | `youtube_v20_assign` | full download, **custom** theme assignment |
| Paste a YouTube URL for a game | `set_youtube_custom_music` | separate direct-link download route |
| Paste a default theme URL | `set_youtube_fallback_music` | fallback theme assignment |
| yt-dlp controls | `gts_ytdlp_status`, `gts_ytdlp_update`, `gts_ytdlp_install` | installed/latest versions; self-update or verified install |
| Library maintenance | `get_custom_list`, `get_cache_list`, `clear_*`, `export_collection`, `import_collection` | tracked state, backups, media cleanup |

## Persistent data and audio (inspect current code before modifying)

The Lua backend derives platform-aware `DATA_DIR`; on Linux, it chooses XDG data home or `~/.local/share` and a Millennium/plugin subpath. On Windows it uses the Millennium install path and `plugins/game-theme-song-data`. The downloader first prefers its own data-folder `yt-dlp(.exe)` then PATH. Saved audio for Steam's loopback player is under Steam's `steamui/game_theme_song/`; backup tracks and indexes live under `millennium/game-theme-song-auto-cache` and `millennium/game-theme-song-custom` (derived from Steam path). Do not assume installation directory equals writable data directory on Linux or Steam Deck, or that a Linux shell handles Windows quotes correctly.

The plugin uses `https://steamloopback.host/game_theme_song/` to play locally saved media. Preserve that integration and filename safety. Existing cache/index recovery markers guard against deleting songs after interrupted startup.

## Tooling and repository metadata

- `package.json`: npm commands and version; `millennium.toml`, `plugin.json`, `.release-please-manifest.json`, `package-lock.json` must agree.
- `scripts/version-sync.mjs`: sync/check versions.
- `scripts/build-assets.mjs`: generated frontend assets.
- `.github/workflows/`: automation (there are multiple overlapping release flows; review before publishing).
- License: MIT, upstream BambooFury credit; maintain in README/CREDITS/LICENSE.

Frontend/Lua lines and function names can change in future commits: use source search as truth, not this document's implicit line numbers.


---

## Build and release

# Development, build, test, and release workflow

## Source of truth

Published GitHub source (`main`) and the user's tested release asset. Keep Git history: https://github.com/SonicCraft/Game-Theme-Song-Fixed. Work on a feature/fix branch and inspect `git diff` before pushing.

## Environment

Runtime: Steam + Millennium. Build: Node.js/npm + `@steambrew/starlight`. Downloader: yt-dlp + FFmpeg; compatible JS runtime (Deno recommended). Windows runtime is the currently user-verified baseline; Linux is experimental. The package ID is unchanged.

## Verified commands

```bash
npm install
npm run version:check
mkdir -p dist
npm run build
```

On PowerShell use `New-Item -ItemType Directory -Force -Path dist | Out-Null` instead of `mkdir -p dist`. During handoff packaging, `npm run version:check` and `npm run build` succeeded on the provided v3.0.1 source with existing installed dependencies. A clean-install test, cross-platform build and live-Steam test are **not** implied by this result.

`npm run dev` uses Starlight watch mode. `npm run version:set -- 3.0.2` is the authoritative version update command when a release is approved. `npm run version:check` verifies package/plugin/TOML/manifest/lock alignment.

## Test requirements per change

- UI code: build the whole frontend (do not check only the edited TS string). Test Steam native component insertion, popup focus, keyboard/touch interactions, Big Picture behavior and window cleanup.
- Backend Lua code: compile **fully assembled** `backend/main.lua`, watch local-var ceiling, test FFI result shape and side effects, exercise failure injection around disk writes.
- Downloader code: test direct link, manual search-confirm, preview, fallback, yt-dlp PATH/local executable, FFmpeg absence, Deno challenges, HTTP failures, cancel/close, and cleanup.
- Storage code: pre-existing song/volume/settings preservation; rollback and `.previous` recovery; no silent destructive cleanups.
- Linux-specific code: distro matrix in [`docs/LINUX-TEST-MATRIX.md`](LINUX-TEST-MATRIX.md); no claims of live testing until reported.

## Release preparation

1. Confirm user acceptance of a **tested build** and requested target version.
2. Run full build, review diff, test in Steam; retain old `.star` and a private backup of music.
3. `npm run version:set -- X.Y.Z` then `npm run version:check`, update README, changelog, notes, and test plan.
4. If release binary is known-good, compute `sha256sum` / `Get-FileHash -Algorithm SHA256`, verify the exact package being uploaded (and metadata). A rebuild is not necessarily binary-identical; do not quietly substitute.
5. Commit only reviewed source and intended docs. Avoid `node_modules`, `dist`, local media, `.env` or personal paths.
6. Inspect `.github/workflows/build-release.yml`, `release-please.yml`, and `publish-v3.0.1.yml` for **overlapping release automation** before tagging/publishing; prior workflows can attach separate rebuilt assets.
7. Publish tag/release with user approval, verify repository commit, release assets and SHA-256 from GitHub before claiming success.

## Recent build failures to prevent

- `git.exe` missing in Windows script: a no-Git build path was created to use a pinned source ZIP.
- TypeScript parse failure: an apostrophe within single quotes in updater text; whole frontend build required to catch it.
- `dist` folder missing: create output folder before running Starlight pack; `starlight pack -o dist` exits 1 with `cannot write dist/...` if it does not exist (verified 2026-12-19).
- Lua `main function has more than 200 local variables`: backend refactor must isolate locals.

## Useful diagnostics

- Collect full Starlight build log (not just screenshot), OS/Node/Starlight versions.
- For yt-dlp failures, capture version, `-v` output and whether local data-folder binary overrides PATH. Scrub usernames/private tokens/links from logs before sharing publicly.
- For runtime failures, Millennium backend and Steam developer console, along with current Steam page AppID/type, help reproduce behavior.


---

## Source provenance

# Source provenance / release baseline

- Repository: https://github.com/SonicCraft/Game-Theme-Song-Fixed
- Upstream: https://github.com/BambooFury/Game-Theme-Song
- Snapshot version: **3.0.1**; published GitHub release: https://github.com/SonicCraft/Game-Theme-Song-Fixed/releases/tag/v3.0.1
- GitHub `main` commit observed **2026-12-19**: `e2717098a03abe283b414e72fb906a57ecff48de`.
- Snapshot source basis: uploaded `Game-Theme-Song-Fixed.zip` from the maintainer's successful Windows build; key files matched the published `main` tree. A network clone was unavailable in the handoff environment, so this archive itself has no `.git` history. To keep history, clone the repository and overlay docs rather than commit the archive as a fresh repository.
- Release asset naming convention (from v3.0.1 onward): `game-theme-song-fixed-vX.Y.Z.star`. The v3.0.1 GitHub release asset is `game-theme-song-fixed-v3.0.1.star` (v3.0.0 was renamed to `game-theme-song-fixed-v3.0.0.star`).
- Starlight always outputs `com.bamboofury.game-theme-song.star` (named after the plugin ID). The repository copy at `release-assets/v3.0.1/com.bamboofury.game-theme-song.star` keeps that build name and is byte-identical to the published `game-theme-song-fixed-v3.0.1.star`. Rename only the uploaded release asset; never change the plugin ID.
- **Public release asset SHA-256:** `b249f6d8555b555407631efbcbe96f9efe6a6719d5d85e6892ac13216929dfe0` (verified against supplied binary and published GitHub asset metadata).
- The locally generated preexisting `dist/` file was *not* byte-for-byte the public release asset, so the handoff excludes `dist/`; preserve the `release-assets/` file as authoritative. The Starlight build was independently run successfully and may generate an independently hashed binary.
- Existing MIT LICENSE/CREDITS/README maintained; no license files were replaced.
- `node_modules/` and generated `dist/` are intentionally excluded; install dependencies locally.
- No source SHA-256 manifest (`SOURCE-SHA256.json`) was committed to the repository; use the git tag `v3.0.1` for forensic comparison instead.
- Test status when packaged: `npm run version:check` passed; `npm run build` passed in a Linux build environment with preinstalled dependencies. Windows Starlight build was reported successful by maintainer; live Linux Steam/Millennium unverified.

**Do not mistake repository source, the build kit, and a binary release asset for interchangeable artifacts.** Keep them versioned and verify an uploaded `.star` separately.


---

## Known follow-ups (verified 2026-12-19, not yet fixed)

Each item is a separate change and needs its own branch/PR and approval. They are recorded here so they are not forgotten or fixed in passing.

- **Build reproducibility:** `npm install`/`npm ci` runs `prepare: starlight lsp`, which rewrites the tracked `.millennium/types/backend/index.d.ts` (currently stale, v3.0.0-era, with a local Windows path) and strips `package.json`'s trailing newline. `.millennium/lsp/` is in `.gitignore`, but 135 files under it are tracked. `npm run build` does not create `dist/`.
- **Dependency mismatch:** CI workflows build with Bun and `bun.lock` (Starlight 1.1.3), while local builds use `package-lock.json` (Starlight 1.1.7).
- **Release workflows:** `release-please.yml` failed on the v3.0.1 push. `build-release.yml` would attach a separately rebuilt `game-theme-song.star` to any release published by a non-`GITHUB_TOKEN` actor, which conflicts with the `game-theme-song-fixed-vX.Y.Z.star` naming and the "never substitute a tested asset" rule. `publish-v3.0.1.yml` is specific to v3.0.1. Workflow changes need explicit approval.
- **Legacy downloader code:** `backend/main.lua` still contains upstream khinsider, Internet Archive, SoundCloud and local-install resolvers although discovery is YouTube-only. Do **not** remove them until it is verified that no path (including fallback, reroll, import/export and cached-entry handling) depends on them and removal cannot regress existing data.
- **Lua locals:** measured with `luac5.1 -l -l`, the main chunk peaks at about 182 simultaneously active locals (198 declared overall) against the 200 limit.
- **Leftovers:** `frontend/settings/CacheModal.tsx` is not imported anywhere. Remote branches `release/v3.0.1` (content identical to `main`) and an upstream `release-please--branches--main--components--game-theme-song` remain.
- **Published release body:** the v3.0.1 GitHub release text still tells users to download `com.bamboofury.game-theme-song.star`; changing release text requires explicit approval.
