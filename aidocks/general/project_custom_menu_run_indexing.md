---
name: project_custom_menu_run_indexing
description: "HISTORICAL. custom_menu was replaced by form_menu on 2026-12-25. form_menu is 0-based on BOTH run() and get_item_id(), so re-focus uses focus=res (NOT res-1). The old custom_menu's 1-based-return / 0-based-start mismatch is why res-1 used to be needed."
metadata:
  node_type: memory
  type: project
  originSessionId: 31c6bf49-4057-4cc5-b5a7-1bc2c398767c
---

**Current state (form_menu, since 2026-12-25 — [[project_menu_system_form_menu]]):** `m` is a `form_menu`. `run()` returns a **0-based** index (first item = 0, cancel = -1) and `get_item_id()` is also **0-based**. So `id = m.get_item_id(m.run())` and `if(res == -1)` work with the raw return, AND re-focusing a remembered item uses the returned value directly: **`focus = res;`**. Do not write `res - 1` here anymore.

**History (why `res - 1` ever existed):** the old `custom_menu` (`main/deps/custom_menu.nvgt`, now removed) mixed index bases — `run()`'s `start_position` arg was 0-based, but `run()` RETURNED `current_item + 1` (1-based) while `get_item_id()` expected that 1-based value. The getter and raw return matched, but feeding a saved return back as `start_position` needed `focus = res - 1;` to convert 1-based → 0-based. That un-shift is exactly what the form_menu conversion removed (both sides became 0-based). The bug it originally guarded against hit `settingsmenu()`. See [[project_settings_menu]], [[project_menu_navigation]].
