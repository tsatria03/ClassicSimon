# ClassicSimon memory index

The `[[name]]` links in `CLAUDE.md` and across these memories resolve to `aidocks/general/<name>.md` (the memory files were reorganized into the `general/` subfolder; `aidocks/plans/` holds plan docs). Add a one-line pointer here for every new memory. "Memory" / "memories" always means the `aidocks/` folder. ClassicSimon is a collab/mirror of Keri-marie Kelly's Simon game; it's LIGHTER than the sibling games (LF line endings, no installer), though an encrypted archive (password `ExpertMemorizer`) and a website-update step were added on 2026-12-25. Its includes were reorganized on 2026-08-16 from flat to the sibling `src/includes/main/{deps,functions,globals,menus}/` nested layout, pulled by an `includes/includes.nvgt` manifest.

## Project — what the game is and how it's built
- [Game vision](general/project_game_vision.md) — audio Simon memory game: pick a sound pack + difficulty, memorize and repeat a growing tone sequence; a collab/mirror of Keri-marie Kelly's game; state is in-memory only.
- [Simon pack system](general/project_simon_pack_system.md) — selectable packs under csm/sounds/game/simons/<pack>/ (1..4.ogg + fail.ogg); find_directories enumerates, load_simon_pack loads via find_sound (random pick).
- [Path conventions](general/project_path_conventions.md) — src/ (code) + csm/ (assets+launcher) + build/ + releases/ split; the cwd=csm/ trick; the (now-removed) #pragma asset caveat; no data/ folder.
- [Include tree](general/project_include_tree.md) — NESTED src/includes/main/{deps,functions,globals,menus}/ pulled by the includes/includes.nvgt manifest; slim csm.nvgt; globals in dec.nvgt; version.nvgt provides the version; rotation backs sound_pool.
- [Build pipeline](general/project_build_pipeline.md) — csm.py launcher + build/tools.py (SimpleFighter-based, NO installer; as of 2026-12-25 HAS a website-update step + encrypted archive, password ExpertMemorizer); version mirroring; ASSET_FOLDERS=docks,lib,sounds.
- [Audio model](general/project_audio_model.md) — 4 tones + fail as direct `sound` objects (not spatial); form_menu's own pool for menus; clips cwd-relative to csm/.
- [Sound reorg (2026-12-25)](general/project_sound_reorg.md) — packs→sounds/game/simons/, logo→sounds/main/misc/, menu sounds→sounds/main/ui/menu/ (renamed; close reuses enter, edge reuses click); all code repointed.
- [Repo hygiene](general/project_repo_hygiene.md) — .gitattributes enforces LF here (NOT CRLF like the siblings); gitignore hides only New File*.txt/lib/releases (so build/tools.ini + site_updater.ps1 are tracked); CLAUDE.md + aidocks committed.
- [Engine pinned to nvgt2](general/project_engine_pinned_nvgt2.md) — runs on the legacy fork at C:\nvgt (BASS); miniaudio would be C:\nvgt2 (not installed); no in-code relaunch; don't target it or suggest upgrading.

- [Settings menu](general/project_settings_menu.md) — Play/Settings/Exit; settingsmenu() holds on/off toggles for "Play logo at startup" (logoplay) and "Spoken hints" (simspeech), with per-item focus tracking; both now persist across launches.
- [Save data layout](general/project_save_data_layout.md) — AppData .csg saves (NOT ToyMania's .tmg), SPLIT 2026-12-25: settings.csg (st: menumusvolume/logoplay/simspeech) in tsatria03/ClassicSimon/preffs/, scores.csg (sc) in .../saves/; savePath creates preffs, scoresPath creates saves; both files encrypted with dev-set per-file keys (never regenerate a key — it orphans existing saves); no startup load wiring (loads are lazy).
- [Menu navigation](general/project_menu_navigation.md) — menu chain + RETURN-based back-out; escape from a game/learn tones goes to the pack's menu via the quit_to_pack flag; never call mainmenu() to go back (it's called once, at startup).
- [Pack config (info.cmf)](general/project_pack_config.md) — per-pack timing tuning via csm/sounds/game/simons/<pack>/info.cmf (key=value, colon lists easy:medium:hard:insane); parsed by class cmf in main/parsers/game_parser.nvgt into the packinfo global; every value falls back to the game default (empty/missing file = unchanged).
- [Game modes](general/project_game_modes.md) — four modes (gamemode 1-4) as a 2x2 of carryover×direction: Classic, Classic Reverse, Shuffle, Shuffle Reverse; modemenu() before diffmenu(); switches in next_round() (regenerate for 3/4) and game_loop() (backward for 2/4).
- [Score tracking](general/project_score_tracking.md) — best single-game score per pack per MODE per difficulty, saved to scores.csg via record_score/score_line (scorefuncts.nvgt); recorded in game_over when !autopilot ("New best score!" only when beating an existing record); View scores is a mode-picker drill-down (viewscores → viewscores_mode).

- [Menu system (form_menu)](general/project_menu_system_form_menu.md) — the shared menu `m` is a form_menu, converted from custom_menu 2026-12-25; 0-based run()/get_item_id so re-focus is focus=res; run(focus,false,true) to reopen+speak; setupmenu rewritten (reset(true); wrap/first_letter on, side_scrolling/speak_position_information off; play_music since form_menu doesn't auto-start); autopilot Yes/No starts focus on No; deps swapped custom_menu→form_menu (+ form/sound_pool/speech refreshed from Legacy).
- [Menu index bases (historical)](general/project_custom_menu_run_indexing.md) — HISTORICAL: custom_menu's 1-based-return / 0-based-start mismatch (why focus=res-1 once existed); superseded by form_menu (0-based both → focus=res). See Menu system above.

## NVGT / AngelScript gotchas — these cause compile failures (game won't launch)
- [AngelScript braceless if](general/project_angelscript_braceless_if.md) — a braceless if/else governs one statement; a second orphans the else → compile error.
- [AngelScript reserved words](general/project_angelscript_reserved_words.md) — never name a variable `out` (or in/inout/shared/final/from…); reserved keyword → compile error.
- [NVGT key_pressed one-shot](general/project_nvgt_key_pressed_oneshot.md) — key_pressed() is consumed on first read each frame; read a multi-purpose key once and branch inside.
- [NVGT sound preload cache](general/project_nvgt_sound_preload_cache.md) — sound.load caches by filename; reusing a name for changed audio replays the old clip; use a fresh name or allow_preloads=false.

## Feedback — how the dev wants you to work
- [Confirm before implementing](general/feedback_confirm_before_implementing.md) — a design discussion or any `?` is a request for a plan, not a green light to edit; wait for explicit go-ahead.
- [Ask one question at a time](general/feedback_ask_one_question_at_a_time.md) — surface ONE question per turn and wait; don't batch a numbered list.
- [List modified files](general/feedback_list_modified_files.md) — end every editing turn with a bare-filename "Files changed:" list; then note whether a relaunch is needed.
- [Don't run or build the game](general/feedback_dont_run_or_build_the_game.md) — never launch/compile (csm.py, tools.py, nvgt -c); edit and report, the dev runs and verifies.
- [Verify code while fixing](general/feedback_verify_code_while_fixing.md) — re-locate by symbol not line number, confirm the finding is true, flag adjacent bugs.
- [Check git log for commits](general/feedback_check_git_log_for_commits.md) — the dev commits between turns; check git log/status before assuming commit state; don't commit unless asked.
- [Stage commits before big changes](general/feedback_stage_commits_before_big_changes.md) — flag a commit break point before a risky stage so safe pieces land first.
- [CLAUDE.md length limit](general/feedback_claudemd_length.md) — keep CLAUDE.md a dispatcher under 40,000 chars; move detail into memory files.
- [Changelog rules](general/feedback_changelog_rules.md) — docks/changelog.txt: player-facing prose, reverse-chronological, a record not a manual; bump version.txt with each block.
- [Dock line length 1024](general/feedback_dock_line_length_1024.md) — keep every line in csm/docks/ at or under 1024 chars; the screen reader splits longer lines.
- [One-sentence game messages](general/feedback_one_sentence_game_messages.md) — in-game spoken feedback is exactly one sentence; no trailing advice.
- [Menus stay silent on cancel](general/feedback_menus_say_canceled.md) — REVERSED 2026-08-16: menus/input must NOT speak "canceled" on escape/Back/No; the dev wants nothing to say canceled (legacy filename slug).
- [Yes/no menu labels](general/feedback_yes_no_menu_labels.md) — label items exactly Yes/No (Yes first); context goes in the prompt.
- [Don't modify dep includes](general/feedback_dont_modify_deps.md) — never edit files under src/includes/main/deps/ (form_menu, speech, savedata, etc.); they're vendored/read-only, work around them in game code (exception: setupmenu.nvgt there is game glue; and swapping in an upstream Legacy copy wholesale is fine).
- [Multiline comment style](general/feedback_multiline_comment_style.md) — multi-line comments use one /* */ block, not stacked //.
- [Don't flag indentation](general/feedback_dont_flag_indentation.md) — AngelScript ignores indentation; don't flag whitespace or reformat.
- [No CRLF normalization](general/feedback_no_crlf_normalization.md) — don't run a manual normalizer; preserve each file's ending. NOTE this repo is LF, unlike the CRLF siblings.
- [Update build/version.txt](general/feedback_update_build_version_txt.md) — version.txt is the single source of truth; never hand-edit the generated version.nvgt.
