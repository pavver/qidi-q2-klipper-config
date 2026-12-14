# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Copilot, Cursor, …) working on this repository or using it to set up a **QIDI Q2** 3D printer.

## What this repository is

A Klipper/Moonraker config for the QIDI Q2 (270×270 mm bed, CoreXY, load-cell probe) used **without a QIDI Box**. All tweaks live in `custom_overrides.cfg`, which is included at the very end of the printer's stock `printer.cfg`. Stock QIDI files are never edited. See `README.md` for the user-facing list of changes.

If a user asks you to customize Klipper on a QIDI Q2, start from `custom_overrides.cfg` and extend it. Do not rewrite stock files from scratch.

## Layout

| Path | Content |
| --- | --- |
| `custom_overrides.cfg` | All tweaks. Overrides stock sections and macros. |
| `stock/<firmware>/` | Untouched stock config folder of each QIDI firmware version (reference only, never deploy as-is). |
| `fixes/<firmware>/` | Fixes for bugs of one firmware version (run on the printer over SSH). |
| `docs/` | README banner: `banner.svg` (source) and `banner.png`. |
| `README.md`, `README.uk.md` | Documentation, English and Ukrainian. Keep both in sync. |

## Rules

* **Never edit files in `stock/`.** They are reference copies. A new firmware gets a new `stock/<version>/` folder.
* **All config changes go into `custom_overrides.cfg`.** Klipper merges sections: a later section overrides only the options it lists, a later `[gcode_macro X]` replaces the whole macro.
* **Overriding a stock macro means copying all of it** from `stock/<current firmware>/klipper-macros-qd/gcode_macro.cfg`, then changing it. Mark every change with a `# [custom]` comment, so it can be re-ported after the next firmware update. List the copied macros in the file header and in the README.
* Section names are case-sensitive (`prepare_filament_dry` is lowercase; the touchscreen calls it by that name).
* Keep QIDI Box behavior intact: tweaks that only make sense without a Box must check `printer.save_variables.variables.enable_box`.
* Comments in config files are in English. `README.uk.md` is in Ukrainian.
* `printer.cfg` on a real printer ends with a `#*# SAVE_CONFIG` block with per-printer calibration. Insert `[include custom_overrides.cfg]` right before it; never replace the user's `printer.cfg`.
* Do not commit `MCU_ID.cfg`, `saved_variables.cfg` or config backups: they are printer-specific.

## After a QIDI firmware update

1. Download the printer's config folder into `stock/<new version>/` before changing anything (without the files above).
2. `diff -ru --strip-trailing-cr stock/<old>/ stock/<new>/`.
3. For every macro copied into `custom_overrides.cfg` that changed in stock, port QIDI's change and keep the `[custom]` edits.
4. Update the "Tested on firmware" lines in `custom_overrides.cfg` and both READMEs, and add a "What QIDI changed" section.
5. Update the firmware version in `docs/banner.svg` and re-render `docs/banner.png` (`rsvg-convert -w 1280 -h 640`).

## Checking and deploying

* Before deploying, check that the file parses: Python `configparser` (with `strict=False`, `inline_comment_prefixes=('#', ';')`) and a Jinja2 compile of every `gcode` option using Klipper's delimiters.
* Moonraker API on `http://<printer-ip>:7125`:
  * upload: `POST /server/files/upload` with `root=config`;
  * restart: `POST /printer/firmware_restart`;
  * state: `GET /printer/objects/query?configfile&webhooks`;
  * run G-code: `POST /printer/gcode/script?script=...`;
  * console history: `GET /server/gcode_store`.
* **Never send motion or heater commands while the printer is printing**, and confirm with the user before moving the toolhead: they should be watching the printer.
* Test checklist after a change: Klipper reaches `ready`; the overridden options show up in `configfile.settings`; one real print runs `PRINT_START` (no cut / purge without a Box, Z tilt, mesh), and `CANCEL_PRINT` / `PRINT_END` finish cleanly.
