---
name: project_build_pipeline
description: "csm.py launcher + build/tools.py (SimpleFighter-based, NO installer; HAS a website-update step and an encrypted archive as of 2026-12-25); version mirroring; ASSET_FOLDERS=docks,lib,sounds."
metadata:
  node_type: memory
  type: project
  originSessionId: 9c2aa66a-3d36-4ec3-8742-42265704afb7
---

No test suite or linter. Running and building are scripted but manual; **the dev runs them, not Claude** ([[feedback_dont_run_or_build_the_game]]).

**Launcher — `csm/csm.py`:** runs `../src/csm.nvgt` under `C:\nvgt\nvgt.exe` with cwd = `csm/` (the [[project_path_conventions]] cwd trick), `CREATE_NO_WINDOW`, hides its own console, and watches ~5s for an early compile-error exit → writes `csm/errors.txt` (+ a popup) on failure, otherwise detaches. Absent/empty `errors.txt` = no errors. It mirrors `build/version.txt` → `src/includes/version.nvgt` before launch (LF).

**Release — `build/tools.py`** (via `build/tools.bat`, or **5** flag args non-interactively: skip_compile skip_package skip_release skip_website skip_empty_release). It is SimpleFighter's pipeline trimmed for this game — **NO Inno installer**, but as of 2026-12-25 it DOES have an encrypted archive and a website-update step (the dev added them; this overrode the earlier "mirror game, no password" stance). Interactive menu = commit tools (commit / undo / push / history / create-tag) + release stages (6 full / 7 compile / 8 package / 9 release / 10 website / 11 exit):
- **compile:** mirror version into `version.nvgt`, run `nvgt -c -Q csm.nvgt` from `src/` (bundle lands in `src/csm`), copy `docks`,`lib`,`sounds` (`ASSET_FOLDERS`) from `csm/` into the bundle, move it to `releases/windows/ClassicSimon_windows_portable_password_is_ExpertMemorizer/csm`.
- **package:** an **encrypted 7z portable archive** `ClassicSimon_windows_portable_password_is_ExpertMemorizer.7z` — `-pExpertMemorizer -mhe=on` (header encryption too). PASSWORD comes from `tools.ini [game] password`; the folder/archive embed `_password_is_<PASSWORD>` like the sibling games.
- **release:** `gh release create`, attaching the archive.
- **website:** `do_website_update` runs `build/site_updater.ps1` against `SITE_HTML` (the game's page in the `tsatria03.github.io` repo, `projects/games/ClassicSimon/index.html`), rewriting the `ClassicSimon V<n>` text and the `releases/download|tag/V<n>` tag, then commits + pushes that repo. NO site `version.txt` (ClassicSimon has no in-game auto-updater). The ps1 does NOT rewrite the archive filename, so the password rename was a one-time manual edit of the page's download link.

**`csm/lib`** holds the runtime DLLs (BASS/bass_fx/bassmix, Tolk/SAAPI64/nvdaControllerClient64/zdsrapi, phonon, nvgt_curl) plus `7zr.exe`/`lame.exe`; it's gitignored but present locally and MUST be in `ASSET_FOLDERS` so compiled builds carry it. **Config:** `build/tools.ini` `[game]` name + password + nvgt_file, plus a `[site]` section (html/repo/path) for the website step; shared `nvgt`/`sevenzip`/`gh` paths in `~/.game_tools/tools.ini`. Version source of truth is `build/version.txt` ([[feedback_update_build_version_txt]]). If a `nvgt -c` compile ever fails on `#pragma asset sounds` (looks for `src/sounds`), drop that pragma — tools.py already copies the assets ([[project_path_conventions]]).
