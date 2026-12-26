# Commit plan — 2026-12-25 session (form_menu + reorg)

Three grouped commits for this session's work. The dev approved the 3-group plan.
A menu bug was found and must be FIXED before Commit 2 is made (the fix lands in Commit 2).
Do NOT push unless the dev asks. Do NOT commit until the dev gives the go-ahead.

## Ordering
1. Build tools (independent, safe).
2. Game code (after the pending menu-bug fix).
3. Memory + docs (describe the code, so they go last).

## Why files cannot be split finer without hunk staging
- `menu.nvgt` holds BOTH the menu conversion (run/focus, autopilot focus) AND the sound repoint (pack enumeration).
- `dec.nvgt` holds BOTH the menu conversion (`form_menu m`) AND the save split (savePath/scoresPath, st/sc paths).
The 3-group plan keeps each file whole by putting all game code in one commit (Commit 2).

## Not part of this session (leave for the dev)
- `csm/docks/readme.txt` — the dev's own working-tree edit. Do NOT stage it. Dev commits it separately if wanted.

## Line endings
Dep files on disk are LF. git's "CRLF will be replaced by LF" warnings are about the old committed blobs; `git add` normalizes to LF (eol=lf). Several deps (bgt_compat, instance, rotation, savedata, sound_pool, speech) are line-ending-only vs HEAD — effectively no content change after normalization. Real dep content changes: form.nvgt (large), dlgplayer.nvgt (1 line), custom_menu.nvgt (removed), form_menu.nvgt (new).

## Commit 1 — build tools (password + website updater)
Files:
- build/tools.ini
- build/tools.py
- build/site_updater.ps1 (new)
Commands:
    git add build/tools.ini build/tools.py build/site_updater.ps1
    git commit -m "Major build enhancements."
Covers: archive now encrypted (`-pExpertMemorizer -mhe=on`, name carries `_password_is_`), a website-update step (`do_website_update` + `site_updater.ps1`) targeting projects/games/ClassicSimon on the github.io repo, plus a Website-only menu item and a fifth CLI flag.

## Commit 2 — game code (form_menu conversion, sound repoint, save split)
MAKE THE MENU-BUG FIX FIRST, then stage.
Files:
- src/csm.nvgt
- src/includes/main/globals/dec.nvgt
- src/includes/main/menus/menu.nvgt
- src/includes/main/functions/gamefuncts.nvgt
- src/includes/main/functions/scorefuncts.nvgt
- src/includes/main/deps/ (form_menu.nvgt new; custom_menu.nvgt removed; form/dlgplayer/instance/rotation/savedata/sound_pool/speech/bgt_compat; setupmenu.nvgt)
Commands:
    git add -A src/
    git commit -m "Converted the menu system from custom_menu to the new form menu, repointed the reorganized sound folders, and moved scores into a separate saves folder."
Note: `git add -A src/` captures the form_menu.nvgt addition AND the custom_menu.nvgt deletion. Alt terse message if the dev prefers: "Major code enhancements."

## Commit 3 — memory and docs (aidocks reorg + session record)
Files:
- CLAUDE.md
- aidocks/MEMORY.md
- the aidocks flat-to-general/ move (flat `aidocks/*.md` deletions + new `aidocks/general/` contents)
- aidocks/plans/ (this plan)
Commands:
    git add -A aidocks CLAUDE.md
    git commit -m "Major memory enhancements."
Covers: the aidocks reorg into general/ (plans/ added), two new memories (project_menu_system_form_menu, project_sound_reorg), and updates recording the build/menu/sound/save changes across the existing notes, MEMORY.md, and CLAUDE.md.

## After all three
- Verify: `git status` clean except csm/docks/readme.txt (and anything the dev chooses to leave).
- Do NOT push unless asked.
