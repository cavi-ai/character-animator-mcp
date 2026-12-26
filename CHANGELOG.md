# Changelog

Versions come from git tags; a pull request adds its lines under Unreleased and never edits a version.

## Unreleased

## 0.2.1 - 2026-12-26

### Fixed

- Bringing Character Animator to the front recognizes its focused sheet or window, including a window drawn in more than one on-screen layer.
- Mission Control focus works on macOS 26, where the Mission Control launcher exits as soon as it opens.

## 0.2.0 - 2026-11-21

### Added

- `capture` returns the window PNG as image content, at most 1568 px on its long side, beside its receipt.
- `operation_control` `confirm_cancelled_import` asks the user through MCP elicitation when the client supports it;
  its result and receipt record `confirmation` as `elicited` or `caller_reported`.

### Changed

- `inspect` lists the visible Project panel rows as `project_items` and reports `timeline_selection`.
- `import_media` and `scene_action` `add_to_new_scene` wait for Character Animator and report `completion` `observed`
  with the new Project row as `project_item`.
- `scene_export` waits for the exported frames, WAV and sidecars and reports `completion` `observed` with
  `frame_count`, `frames`, `wav`, `json` and `xml`.
- `scene_action` adds `set_work_area_to_selection`.
- `operation_control` adds `reconcile_import`, which resolves an unknown import from its new Project row without
  quitting Character Animator.
- An unknown outcome's `next_action` is `inspect`.
- `session_control` and `operation_control` refuse an argument their action does not use.
- A tool that fails on a runtime or OS error returns that error's message.
- Menu actions reach Character Animator without bringing it to the front, and `import_media` hands a PSD to the
  running application as it does a WAV.
- A request that brings Character Animator to the front hands the front back to the application that had it.
- A `PROJECT_ITEM_AMBIGUOUS` message lists the Project panel rows it read.
- The native helper launches through `cavi_mcp_core.owned_exec`, so it registers with the process owner that
  `CAVI_MCP_PROCESS_OWNER` names.

### Fixed

- A rejected `project_prepare_copy` removes its temporary copy when the source has read-only folders, and reports
  an unknown outcome when the copy cannot be removed.
- `export_inspect` and `export_ingest` accept the 32-bit float WAV that the PNG Sequence and WAV export writes, and
  report the audio's `sample_format`.
- `import_media` completes when the Import chooser's location popup carries no URL; the selected file row's URL
  proves the chosen file.
- Chooser observation walks the focused window first and only the last three columns of the Import column browser,
  so a deep folder chain no longer truncates the tree before the selected file.
- A native chooser step waits for three observations before deciding a slow observation was stable.
- `project_select` reads the Project panel at full resolution from the main window, so short names such as `Pip`
  and rows behind a type icon are found.

## 0.1.0 - 2026-11-19

- The server moved here from `cavi-adobe-mcp`.
- Added the documentation tree, its build and verification, and a release documentation artifact.
