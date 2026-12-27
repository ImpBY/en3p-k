# Changelog

## 2026-12-27

`START_PRINT` knows the textured side of the plate.

- `extension/start_end.cfg`: `START_PRINT` takes the plate from the slicer as `PLATE` (for OrcaSlicer: `PLATE="{curr_bed_type}"`). When its name holds "textured", the nozzle goes 0.055mm lower: the tap finds the tops of the texture, while the plastic also fills what lies between them. Measured with PETG as 0.057 +-0.008mm. Without `PLATE`, or with any other one, nothing changes.
- `extension/btt_eddy_duo.cfg`: `EDDY_TAP` takes `SPACING`: it then taps at five points instead of one and averages them. `START_PRINT` uses it on a textured plate, where a single tap once stood 0.033mm above the mesh.
- `extension/btt_eddy_duo.cfg`: `Z_OFFSET_APPLY_PROBE` leaves the part for the plate out of `tap_z_offset` as well.

## 2026-12-26

`START_PRINT` keeps the nozzle clean through the bed scan and brushes it again right before the print.

- `extension/start_end.cfg`: the filament is pulled back 7mm before the brush wipe, tap and mesh, and returned at printing temperature before the purge. The pull-back runs at `max(180, EXTRUDER - 30)`, because the tap window (165-185C) can sit below `min_extrude_temp` (170); the nozzle then cools back to the tap window.
- `extension/nozzle.cfg`: `_SCAN_RETRACT` and `_SCAN_UNRETRACT` keep the pulled-back state in `[save_variables]`, so a start cancelled or shut down in between does not pull back twice, even after a Klipper restart. `CANCEL_PRINT` does not return the filament: it also runs on errors, where a rejected cold extrusion would stop it before the heaters go off.
- `extension/start_end.cfg`: after the hot purge the filament is pulled back again before the brush and returned at the start of the prime line, instead of a 2mm retract and five straight passes: the nozzle kept oozing and smeared the plastic over its cone. The purge runs without a pause, at 2.5mm/s with a 0.4mm nozzle and slower in proportion to the area of a smaller one, and the brush makes three passes, so the print starts sooner.
- `extension/nozzle.cfg`: `CLEAN_NOZZLE_BRUSH` brushes in overlapping circles (radius 1.5mm) instead of straight passes, so the cone is reached from all sides; `PASSES` sets the number of passes along it (default 3: there, back, there), always odd, so the nozzle ends away from the plastic left at the start of the brush.
- `extension/nozzle.cfg`: `_PRIME_LINE` returns the filament and prints a 100mm line along the front bed edge (X3.5-103.5, Y2, 11mm of filament with a 0.4mm nozzle, to push out the air the pull-back lets in), 0.2mm above the tapped Z=0, without the shift of the active mesh. The model follows at once, without a retract or a move back to X0 Y0. A pass over the left bed edge and a zigzag in the front left corner were tried first.
- `extension/start_end.cfg`: `START_PRINT` takes the nozzle diameter from the slicer as `NOZZLE` (for OrcaSlicer: `NOZZLE={nozzle_diameter[0]}`) and falls back to `nozzle_diameter` in `core/mcu.cfg`; the purge speed, the prime line speed and its filament follow it.
- `extension/start_end.cfg`: `END_PRINT` turns the part fan on at 20% with its first command instead of after parking, to cool the nozzle and the oozing plastic. It does not pull the filament back: the slicer has already retracted.
- `core/mcu.cfg`: inserting filament clears the saved pulled-back state.
- `extension/start_end.cfg`: `START_PRINT` raises Z by 0.45um for every degree the printing temperature lies above 210C, the temperature `tap_z_offset` was tuned at: the tap is made at 170C at most, and the nozzle keeps growing after it. PLA at 210C prints as before, PETG at 245C 0.016mm higher.
- `extension/btt_eddy_duo.cfg`: `Z_OFFSET_APPLY_PROBE` leaves that part out of `tap_z_offset`, so a babystep can be saved with any filament.

## 2026-12-25

- Removed `extension/klipper_lcd.cfg` (`_LCD_BED_LEVELING`, `_LCD_LEVELING_SAVE`): the KlipperLCD panel has had no leveling screen since its firmware rework, and nothing calls these macros.

## 2026-10-18

Moonraker behind HTTPS with authorization. nginx on the host now publishes Fluidd under a single HTTPS name (plain HTTP redirects there, Mainsail is no longer published), so Moonraker itself no longer has to face the LAN.

- `moonraker.conf`: `[server] host: 127.0.0.1` instead of `0.0.0.0`, so the port cannot be called directly to skip authorization.
- `moonraker.conf`: `[authorization] trusted_clients` is only `127.0.0.1` (klipperlcd, mcu-firmware-sync, KIAUH); LAN clients log in or send the API key. `force_logins` stays `False`, because `True` would also drop trust from localhost. `cors_domains` is gone: Fluidd is served from the same origin as the API, and the `*.lan`, `*.local`, localhost and hosted Mainsail/Fluidd entries are no longer needed.
- Clients that called `http://<host>:7125` from another machine (slicer profiles, `3Dprinter-tools` run from a workstation) now go through `https://<printer-host>` with the API key.

Site-specific values leave the public repository.

- `moonraker.conf`: `[update_manager klipperlcd]` and `[update_manager 3dprinter-tools]` are gone; both clones come from a self-hosted forge, so their sections move to the local `~/printer_data/config/moonraker.conf` below the include. Without them the repository config loads cleanly and simply does not track those two clones.
- `moonraker.conf.tmpl`: commented example of both sections with a placeholder origin. Moonraker merges a section repeated in the local file with the included one, option by option, and the local value wins; a section repeated within one file is a config error.
- `moonraker.conf`: the power device examples use placeholder addresses.

## 2026-09-17

Layout on the host: the checkout moves from `~/printer_data/config` to `~/printer_data/config/en3p-k`. Moonraker's update_manager keeps its repository path read-only in the UI, so nesting it leaves the rest of the config root editable while the repository files stay delivered by Update and never get dirty.

Module model replaces the `.enabled.cfg`/`.disabled.cfg` suffixes: `core/*.cfg` always on, `extension/*.cfg` on by default, `optional/*.cfg` used by copying the file into `~/printer_data/config/include/`, from which every `*.cfg` is loaded; local additions go there too and `printer.cfg` is never edited by hand. Renamed: `extension/*.enabled.cfg` -> `extension/*.cfg`; `extension/{btt_adxl345v2.0,eddy_calibration,leveling_corners,pid}.disabled.cfg` -> `optional/*.cfg`.

- `printer.cfg.tmpl`: includes `en3p-k/core/*.cfg`, `en3p-k/extension/*.cfg` and `include/*.cfg`.
- New `moonraker.conf.tmpl`: the local `~/printer_data/config/moonraker.conf` is just `[include en3p-k/moonraker.conf]`.
- `moonraker.conf`: `[update_manager en3p-k-config] path: ~/printer_data/config/en3p-k`.

Config side of the unattended Eddy calibration chain (`3Dprinter-tools/eddy-calibrate/eddy_calibrate.py`).

- `extension/btt_eddy_duo.enabled.cfg`: `[temperature_probe eddy]` gets `calibration_position: 115, 115, 5`, `calibration_extruder_temp: 170`, `extruder_heating_z: 50` and `calibration_bed_temp: 100`, so Klipper itself positions the toolhead, holds the nozzle at the tap-safe temperature and heats the bed during drift calibration (bed max_temp is 110).
- `extension/eddy_calibration.disabled.cfg`: `EDDY_CALIBRATE_CURRENT` puts the sensor (not the nozzle) over the bed center about 20mm up, as the Klipper docs require, and runs `LDC_CALIBRATE_DRIVE_CURRENT` itself when Z is homed; it used to ask for ~1mm. `EDDY_CALIBRATE_DRIFT` wipes the nozzle and leaves positioning and heating to the new `[temperature_probe eddy]` options.

## 2026-09-15

Checked against Klipper `v0.13.0-762` (host updated on the dev channel): no incompatibilities in the active configuration. The only API change touching this config is `TEMPERATURE_PROBE_CALIBRATE METHOD=tap` -> `MANUAL_METHOD=tap`, which the repository did not use.

- `extension/eddy_calibration.disabled.cfg`: `EDDY_CALIBRATE_PROBE` and `EDDY_CALIBRATE_DRIFT` take the Z reference from a nozzle tap (`MANUAL_METHOD=tap`, Klipper >= v0.13.0-762) instead of the TESTZ/ACCEPT paper test; `METHOD=manual` restores the paper test, and both fall back to it automatically while `tap_threshold` is not calibrated (fresh sensor). `EDDY_CALIBRATE_DRIFT` takes `TARGET` and `STEP` (defaults 60/2) and records the method for `EDDY_CALIBRATE_DRIFT_NEXT`, which must request the same one. Drift samples are now taken automatically at every temperature step. `EDDY_CALIBRATE_ALL` guide reordered: tap threshold before drift.
- `extension/btt_eddy_duo.enabled.cfg`: `[temperature_probe eddy] resting_z: 5.0` (default 0.4) so every drift sample starts its tap 3-20mm above the bed, as Klipper requires for contact detection.

## 2026-08-06

Decided part of the OrcaSlicer cross-check proposals (2026-07-05); the bed preset proposal was dropped, `display_connector.cfg` no longer exists and KlipperLCD already keeps ABS at 100C.

- `extension/fan_control.enabled.cfg`: `FAN_LAYER_CHECK` takes `TARGET` (default `3`) instead of a hardcoded layer number, and the example call in the header comment closes its brace. The slicer profiles pass no `TARGET`, so behavior is unchanged.
- `extension/nozzle.enabled.cfg`: default `EXTRUDER_TEMP` of `CLEAN_NOZZLE` and `CLEAN_NOZZLE_BRUSH` raised from 170 to 175, so a default purge clears `min_extrude_temp` (170) with a margin for sensor noise. The tap phase is unaffected: it passes its own capped temperature with `PURGE=0`.
- `core/mcu.cfg`: note on `nozzle_diameter` that the value is static and does not track nozzle swaps.

## 2026-07-10

- New `extension/klipper_lcd.enabled.cfg`: integration macros for the KlipperLCD service (`_`-prefixed so Fluidd hides them).
  - `_LCD_BED_LEVELING`: `BED_LEVELING SAVE=0` + `RESPOND MSG="LCD:LEVELING_DONE"` completion marker (the LCD shows the mesh grid on it).
  - `_LCD_LEVELING_SAVE`: resets LCD-controlled toggles to defaults (fan off, filament sensor enabled, light off) and runs `SAVE_CONFIG`.

## 2026-07-07

Macro cleanup: removed unused macros, moved rare calibrations into pluggable `.disabled.cfg` modules.

- Removed macros:
  - `BED_SCREWS_MANUAL` (broken: calls `BED_SCREWS_ADJUST` but no `[bed_screws]` section exists).
  - `VERIFY_BED_LEVEL` (duplicate of `LEVEL_BED_SCREWS`).
  - `BED_LEVELING_QUICK`, `LOAD_MESH`, `CLEAR_MESH` (trivial wrappers; the tap workflow builds a mesh every print, Fluidd has UI for profiles).
  - `PID_Quick` (trivial composition of `PID_Hotend` + `PID_Bed`).
  - `EMERGENCY_STOP`, `RESTART_KLIPPER`, `MOTORS_OFF`, `HEATERS_OFF`, `FANS_OFF` (all covered by built-in Fluidd controls; the real e-stop is the Fluidd M112 button). `ALL_OFF` now calls `_SYSTEMS_OFF` directly.
- New pluggable modules (rename to `.enabled.cfg` to use):
  - `extension/eddy_calibration.disabled.cfg`: one-time Eddy setup macros moved out of `btt_eddy_duo.enabled.cfg` (`EDDY_CALIBRATE_CURRENT`, `EDDY_CALIBRATE_PROBE`, `EDDY_CALIBRATE_DRIFT`/`_NEXT`/`_STOP`, `EDDY_CALIBRATE_ALL`). `EDDY_CALIBRATE_TAP` stays enabled (needed on every nozzle change).
  - `extension/leveling_corners.disabled.cfg`: paper-test corner leveling (`LEVEL_CORNERS`/`LEVEL_CORNERS_NEXT`) moved out of `leveling_manual.enabled.cfg` as an Eddy-less fallback.
  - `extension/pid.enabled.cfg` renamed to `pid.disabled.cfg` (PID calibration is only needed after hardware changes).
- Deleted `extension/btt_eddy_duo_ng.disabled.cfg` (obsolete Kalico/eddy-ng draft, superseded by native tap).
- Slicer-facing macros verified against the OrcaSlicer profiles and kept: `START_PRINT`, `END_PRINT`, `FAN_LAYER_CHECK`, `M600`.
- Manual follow-up in Fluidd (Settings -> Macros): hide the override/compat macros (`PAUSE`, `RESUME`, `CANCEL_PRINT`, `BED_MESH_CALIBRATE`, `Z_OFFSET_APPLY_PROBE`, `M17`, `M109`, `M190`, `M420`, `M600`, `FAN_LAYER_CHECK`) — Fluidd only auto-hides `_`-prefixed names.

## 2026-07-05

- Switched the Eddy Z-reference workflow from scan-based probing to native Klipper "tap" probing (nozzle contact, requires Klipper >= v0.13.0-700).
- `extension/btt_eddy_duo.enabled.cfg`:
  - Removed the `G28` override, `SET_Z_FROM_PROBE`, `RESTORE_PROBE_OFFSET`, and the `SET_GCODE_OFFSET` runtime-offset machinery (superseded by tap).
  - Added `EDDY_TAP` / `_EDDY_TAP_APPLY`: tap probe at the bed center, then `SET_KINEMATIC_POSITION` makes the contact point the true Z=0.
  - Added `EDDY_CALIBRATE_TAP STAGE=guess|refine|verify` wrapper around `PROBE_EDDY_CURRENT_TAP_CALIBRATE`.
  - `Z_OFFSET_APPLY_PROBE` now folds the current Z G-Code offset into `tap_z_offset` (`METHOD=tap`).
  - `BED_MESH_CALIBRATE` default `METHOD` changed from `rapid_scan` to `scan` (better accuracy per Klipper docs).
  - `EDDY_STATUS` reports `tap_threshold` / `tap_z_offset` instead of the removed runtime offset.
- `extension/start_end.enabled.cfg`: `START_PRINT` caps the extruder at 170C for the tap phase (part fan assists cooldown on hot restarts), wipes the nozzle without purging, runs `EDDY_TAP`, scans the bed mesh, then heats to full printing temperature.
- `extension/nozzle.enabled.cfg`: `CLEAN_NOZZLE_BRUSH` accepts `PURGE=0` and homes via `_HOME_IF_NEEDED` instead of an unconditional `G28`.
- `extension/leveling_auto.enabled.cfg`: `BED_LEVELING` full mesh uses `METHOD=scan`.
- Required on-printer calibration before first use: `EDDY_CALIBRATE_TAP STAGE=guess`, then `refine`, then `verify`, then `SAVE_CONFIG`.
- The `nvm_offset` saved variable is no longer used and may be removed from `variables.cfg`.

Macro audit fixes (same day, after live testing):

- `extension/leveling_auto.enabled.cfg`:
  - `BED_LEVELING` now runs the tap workflow: tap-safe extruder temperature (capped at 170C), brush wipe without purge, `EDDY_TAP` (skippable with `TAP=0`), then a full `METHOD=scan` mesh; the pre-mesh filament purge was removed (it left goop on the nozzle right before probing).
  - `MESH_INFO` rewritten: `printer.bed_mesh` has no `average`/`std_dev`/`mesh_x_count` fields and `mesh_min`/`mesh_max` are XY pairs (this crashed with "tuple object has no element 2"); stats are now computed from `probed_matrix`.
  - `LOAD_MESH` reported stats evaluated before the profile actually loaded; it now delegates to `MESH_INFO` after loading.
- `extension/leveling_manual.enabled.cfg`:
  - `LEVEL_CORNERS` rewritten as a state machine (`LEVEL_CORNERS` -> `LEVEL_CORNERS_NEXT`): `PAUSE` inside a macro cannot stop macro expansion in Klipper, so the old version drove through all corners at once; it also used hardcoded positions with Y=-12.5 outside the reachable range ("Move out of range"). Corner positions are now derived from `screws_tilt_adjust` coordinates plus probe offsets, clamped to axis limits.
  - Removed `LEVEL_BED_SCREWS_LOOP`: same `PAUSE`-inside-macro flaw made it probe five times back to back with no chance to adjust.
  - Header comment updated to the real probe offsets and coordinate model.
- `extension/system_control.enabled.cfg`: removed the nonexistent `M410` from `EMERGENCY_STOP`; fixed mojibake in `SHUTDOWN` messages.
- `extension/mcode_compat.enabled.cfg`: fixed mojibake in `M109`/`M190` messages.
- `extension/btt_eddy_duo.enabled.cfg`: drift calibration messages now state 60C to match `TEMPERATURE_PROBE_CALIBRATE TARGET=60`.
- Note: `PROBE_CALIBRATE` does not exist for `probe_eddy_current`; use `EDDY_CALIBRATE_PROBE` (descend calibration) or `EDDY_CALIBRATE_TAP`.

Expected-behavior alignment (same day):

- `EDDY_TAP` now takes multiple tap samples and averages them (`SAMPLES=3` by default); reports per-sample contact Z, average, and spread, and warns when the spread exceeds 0.025mm. Implemented via `_EDDY_TAP_COLLECT` accumulator (macro templates expand before execution, so results must be gathered by a separate macro after each `PROBE`).
- Bed screw adjustment now uses tap probing: `LEVEL_BED_SCREWS` and `VERIFY_BED_LEVEL` run `SCREWS_TILT_CALCULATE METHOD=tap`. With `METHOD=tap` Klipper measures at the NOZZLE (probe XY offsets are zeroed), so `[screws_tilt_adjust]` coordinates are nozzle positions near the physical screws. A bare `SCREWS_TILT_CALCULATE` without `METHOD=tap` must not be used with these coordinates.
- `[screws_tilt_adjust]` coordinates corrected per owner-confirmed hardware: physical screws form a ~170x170mm square centered on the bed - (30,30), (200,30), (200,200), (30,200); the previous sensor-based values implied a wrong 120x120 layout. Tap points are pulled inward where the Eddy sensor would otherwise leave the bed (+15mm in X at the left screws, -5mm in Y at the rear ones): rear_left 45,195; rear_right 200,195; front_right 200,30; front_left 45,30. The inward offset does not bias leveling: at convergence all points read equal, so a flat bed ends up level.
- `LEVEL_CORNERS` uses the same physical coordinates directly (no offset math).
- Adaptive mesh minimum point count: no config change needed - mainline `bed_mesh.set_adaptive_mesh` clamps the adapted probe count to at least 3 (or 4) per axis, so an adaptive scan always has >= 9 points; verified against klippy/extras/bed_mesh.py.
- Z-offset adjustment via tap was already in place: `Z_OFFSET_APPLY_PROBE` maps to `Z_OFFSET_APPLY_PROBE_ORIG METHOD=tap`, which updates `tap_z_offset` (verified against klippy/extras/probe_eddy_current.py `_save_tap_z_offset`).

Bed mesh switched from sensor scanning to tap probing (same day):

- `BED_MESH_CALIBRATE` (override) default `METHOD` is now `tap`: every mesh point is measured by nozzle contact instead of a sensor reading. Applies to both the adaptive mesh in `START_PRINT` and the full mesh in `BED_LEVELING` (`METHOD=tap ADAPTIVE=0`).
- The override selects the start height per method: `HORIZONTAL_MOVE_Z=5` for tap (tap needs a 3-20mm start; starting at 1mm risks an undetected contact and a crash) and `HORIZONTAL_MOVE_Z=1` for scan/rapid_scan. `[bed_mesh] horizontal_move_z` default changed 1.0 -> 5.0 accordingly.
- The override refuses `METHOD=tap` with an uncalibrated `tap_threshold`.
- `[bed_mesh]` bounds changed from 15,26..195,215 to 45,26..195,200: with tap the mesh points are NOZZLE positions and the Eddy sensor (offset -34.20/+24.15) must stay above the bed at every point (x >= 45, y <= 200); x <= 195 keeps the area valid for scan as well. Trade-off: the leftmost ~45mm and rear ~30mm of the bed are outside the mesh; Klipper extends edge values for prints there.

## 2026-04-13

- Updated the project to Klipper `v0.13.0-623`.
- Updated Eddy configuration for compatibility with Klipper `v0.13.0-623`.
- Replaced deprecated `z_offset` usage in `probe_eddy_current` context with `descend_z`.
- Replaced deprecated `printer.probe.last_z_result` usage with `printer.probe.last_probe_position`.
- Renamed local template variable `z_offset` to `final_probe_z` to avoid deprecated name detection in macros.
- Updated user-facing macro messages to reflect the new meaning:
  - `Z Offset Calibration` renamed to `Descend Z Calibration`.
  - `Runtime Z Offset` renamed to `Runtime Probe Adjust`.
  - `result Z Offset` renamed to `Applied Probe Z`.
  - `Last Probe Result` renamed to `Last Probe Z`.
- Updated files:
  - `extension/btt_eddy_duo.enabled.cfg`
  - `extension/btt_eddy_duo_ng.disabled.cfg`
