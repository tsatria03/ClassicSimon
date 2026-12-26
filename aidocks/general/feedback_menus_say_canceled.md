---
name: feedback_menus_say_canceled
description: "REVERSED 2026-08-16: menus must NOT speak 'canceled' (or any cancel cue) on escape/Back/No. The dev wants nothing to say canceled. (Legacy slug; the rule is now the opposite of the name.)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 9c2aa66a-3d36-4ec3-8742-42265704afb7
---

**Rule reversed on 2026-08-16.** This file used to say every escape/Back/No path should speak `"canceled"`. The dev has since said plainly: **"I don't want anything to say canceled."**

**Current rule:** menus and input flows are SILENT on cancel/back/No. Do NOT add `speak("canceled")` (or any cancel confirmation) to an escape / Back / No branch — just `return`. The filename slug still says "say_canceled" only so existing `[[links]]` keep resolving; the actual rule is the opposite.

**How to apply:** New/edited menus and input boxes return quietly on cancel — no spoken cue. Already removed from `settingsmenu()` and `viewscores()`. Since the 2026-12-25 form_menu conversion ([[project_menu_system_form_menu]]), the menu library (`form_menu`) does NOT speak on cancel, so no workaround is needed there anymore. One vendored dep still has a cancel string in a library flow — `speech.nvgt` ("Canceled" on input cancel) — left as-is unless the dev asks to silence it too. Related UI conventions: [[feedback_yes_no_menu_labels]].
