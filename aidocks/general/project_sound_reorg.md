---
name: project_sound_reorg
description: "2026-12-25 sound reorg: packs moved to sounds/game/simons/, logo to sounds/main/misc/, menu sounds to sounds/main/ui/menu/ (renamed; no separate close/edge files). All code paths were repointed."
metadata:
  node_type: memory
  type: project
---

On 2026-12-25 the dev reorganized `csm/sounds/` and the code was repointed to match. NVGT loads clips at runtime from plain string literals, so the compiler never validates them — a wrong path is a silent/missing sound, caught only by checking the strings against the files on disk, not by `nvgt -c`.

**The moves:**
- **Simon packs:** `sounds/simons/<pack>/` → **`sounds/game/simons/<pack>/`** (still `1..4.ogg` + `fail.ogg` + `info.cmf` per pack). Repointed in `gamefuncts.nvgt` (tone/fail/`info.cmf` loads), `menu.nvgt` (`find_directories("sounds/game/simons/*")`). See [[project_simon_pack_system]], [[project_pack_config]].
- **Logo:** `sounds/misc/logo.ogg` → **`sounds/main/misc/logo.ogg`** (`csm.nvgt`'s `dlgplay`). See [[project_settings_menu]].
- **Menu sounds + music:** `sounds/misc/menu*.ogg` → **`sounds/main/ui/menu/*.ogg`**, RENAMED: `menuclick→click`, `menuenter→enter`, `menuopen→open`, `menuwrap→wrap`, `menumus→music`. Set in `setupmenu.nvgt`.

**No separate close/edge files anymore.** The reorg's menu folder holds only click, enter, music, open, wrap. So `close_sound` reuses `enter.ogg` and `edge_sound` reuses `click.ogg` (matching the sibling games' setupmenu). If the dev adds real close/edge files later, point those two at them.

Full menu-sound wiring and the menu rewrite that reads these paths: [[project_menu_system_form_menu]]. Path/cwd rules (bare `sounds/...` resolves under `csm/`): [[project_path_conventions]]; audio model: [[project_audio_model]].
