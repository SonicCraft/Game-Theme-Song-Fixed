# CLAUDE.md — Game Theme Song Fixed

Steam **Millennium** plugin (fork of BambooFury/Game-Theme-Song v2.2.0, MIT) that plays a game's theme music on its Steam library page. Published baseline: **v3.0.1** (tag `v3.0.1`). Windows is the last user-verified platform; **Linux is experimental and not live-tested**.

Read before nontrivial work:
- [`docs/PROJECT-KNOWLEDGE.md`](docs/PROJECT-KNOWLEDGE.md): history, feature decisions, release invariants, architecture, build/release workflow, known follow-ups.
- [`docs/LINUX-TEST-MATRIX.md`](docs/LINUX-TEST-MATRIX.md): Linux smoke tests and results table.

## Hard rules

- Plugin/package ID `com.bamboofury.game-theme-song` must never change. Do not move storage locations without a tested migration.
- Work from GitHub `main`; never replace it with an uploaded ZIP snapshot.
- One branch and one reviewable PR per distinct change; keep changes scoped to the requested issue. No wholesale refactors.
- Without explicit maintainer approval, do **not**: merge into `main`, force-push, create/modify releases, tags or release assets, change `.github/workflows/`, or delete user data.
- For risky changes to download, playback or persistence code, propose a regression plan before implementing.
- Never claim something works in Steam, Millennium or Linux from compilation, static checks or mocks. Report which of these was actually done: code review, static check, successful build, live Steam test.

## Behavior that must be preserved

- Windows v3.0.1 behavior, downloaded/custom music, caches, backups (`.previous` recovery), per-game volume overrides (0% is a real mute) and the Steam-native UI.
- Preview cache: A→B→A reuses A's 15-second clip; ≤16 per game; clear only on successful Confirm, Cancel/Close, manager close or game change, plus orphan cleanup at startup. Keep a preview after a failed Confirm.
- Music-note button: shown on normal desktop game pages; **not** on Steam Soundtrack pages (Steam Music app type 8192) and not in Big Picture (playback still works there). Both `frontend/core/GamePageMusicNote.ts` and `frontend/core/MusicButtonHook.tsx` need the guard.
- Downloader statuses must be honest: if GitHub or yt-dlp cannot be reached, report unknown/unavailable, never "up to date".
- `backend/main.lua` top-level chunk must stay under Lua's 200 active locals (currently ≈182). Put new helpers inside `do ... end` blocks or a function scope.
- Frontend `ffi(...)` names in `frontend/core/api.ts` must match `---@ffi` global functions in `backend/main.lua`; backend error codes must stay in sync with `frontend/core/youtubeDiagnostics.ts`.

## Build and verify

```bash
npm ci                      # runs `prepare: starlight lsp` (see note below)
npm run version:check       # all 6 version fields must match package.json
mkdir -p dist               # required: build exits 1 without it
npm run build               # build-assets + starlight pack --release -o dist
```

- `npm ci`/`npm install` rewrites tracked `.millennium/types/backend/index.d.ts` and strips `package.json`'s trailing newline. Unless the change is intentional, run `git checkout -- package.json .millennium/types` before committing.
- Lua check (not run by Starlight): `luajit -bl backend/main.lua /dev/null` must succeed. Count main-chunk locals with `luac5.1 -l -l -p backend/main.lua` (on Ubuntu: `apt-get install luajit lua5.1`).
- TypeScript is not a direct dependency, so the build is the frontend check; there is no automated test suite. Use targeted checks plus the Steam walk-through in `docs/PROJECT-KNOWLEDGE.md`.
- A cloud VM cannot test Steam UI integration. If a prerequisite is missing, say so instead of claiming a pass.
- Version bumps only when a release is approved: `npm run version:set -- X.Y.Z`, then `npm run version:check`.

## Releases

- Release asset naming convention: `game-theme-song-fixed-vX.Y.Z.star` (Starlight outputs `com.bamboofury.game-theme-song.star`; rename only the uploaded asset).
- Never substitute a rebuilt `.star` for a maintainer-tested one; rebuilds are not byte-identical. Verify SHA-256 on GitHub after upload. v3.0.1 SHA-256: `b249f6d8555b555407631efbcbe96f9efe6a6719d5d85e6892ac13216929dfe0`.
- Multiple release workflows overlap (`build-release.yml`, `release-please.yml`, `publish-v3.0.1.yml`); review them before any tag or release.

## Repository map

- `frontend/index.tsx`: plugin entry; registers manager windows, music note, polling, launch-stop, focus watch, Now Playing.
- `frontend/core/`: `MainPopup.tsx` (Now Playing/Settings, search, previews, yt-dlp controls), `engine.ts` (playback, fades, volume), `GamePageMusicNote.ts` + `MusicButtonHook.tsx` (music-note button), `api.ts` (FFI bridge), `youtubeDiagnostics.ts`, `i18n.ts` + `languages/`.
- `frontend/settings/`: `LibraryModal.tsx`, `library.ts`, `managerPopups.ts`.
- `backend/main.lua`: storage, YouTube search/ranking, yt-dlp, preview cache, downloads, backups/rollback, version checks, import/export. `backend/json.lua`.
- `scripts/version-sync.mjs`, `scripts/build-assets.mjs`; `release-assets/vX.Y.Z/`: maintainer-verified packages.
