# Creality K1 (K1-FA35, 192.168.1.73 (was .70 until 2026-12-01, .75 on 2026-12-01/02; the router reassigns it: if Moonraker is silent, scan 192.168.1.2-253 on port 7125 with curl -m 1.5 on /server/info)) -> Moonraker + Mainsail/Fluidd (2026-11-07)
Creds: CREALITY_IP_ADDRESS / CREALITY_ROOT_USERNAME / CREALITY_ROOT_PASSWORD in repo .env (value-only; never print).
SSH: root, password auth only. Use SSH_ASKPASS helper (no sshpass installed). Pipe stdin for file uploads
  (don't redirect </dev/null when piping data).

## Printer facts
- Creality Buildroot 2020.02, MIPS, kernel 4.4, Python 3.8.2 (/usr/bin/python3); Creality klippy at /usr/share/klippy-env.
- Klipper API socket: /tmp/klippy_uds. Klipper cfg: /usr/data/printer_data/config/printer.cfg
- /usr/data = mmc 6.5G (persistent). / = overlay with upper on /overlay (mmcblk0p9, 97MB, persistent). Keep big stuff in /usr/data.
- No compiler on the printer; GitHub unreachable from printer; PyPI reachable.
- Port 80 + 8000/9998/9999 used by Creality's own UI/services.

## What's installed
- Moonraker v0.10.0 (last release supporting py3.8; v0.11+ needs >=3.10). Source: /usr/data/moonraker
- venv: /usr/data/moonraker-env (created with --system-site-packages to reuse Creality's compiled PIL 7.0.0, streaming_form_data 1.8.1, pyserial 3.4)
- Extra pip pkgs needed (built --no-build-isolation): MarkupSafe 2.1.5, dbus-fast 2.24.4, libnacl 2.1.0 (uses /usr/lib/libsodium.so)
- Skipped: apprise (PyYAML won't build here) -> notifications unavailable.
- Config: /usr/data/printer_data/config/moonraker.conf (trusted_clients 192.168.1.0/24 = NO API KEY on LAN)
- Mainsail: http://192.168.1.70:8081  (python http.server, /usr/data/www/mainsail)
- Fluidd:   http://192.168.1.70:8082  (python http.server, /usr/data/www/fluidd)
- Control: /usr/data/printer_data/moonraker-ctl.sh {start|stop|status}
- Boot hook: /etc/init.d/S60moonraker -> moonraker-ctl.sh start (boot NOT yet tested by reboot)
- Pre-install backup of printer config: /usr/data/backup-preinstall-20261107/config

## Gotchas
- Moonraker "pip recovery" fires on any missing module and tries to pip-install full requirements; it fails
  on MIPS. Fix = install the missing module manually into the venv, then restart.
- Moonraker logs append; old tracebacks persist in logs/moonraker.log (look at tail).
- `pgrep -f moonraker.py` matches the ssh shell itself; use `ps | grep "[m]oonraker/moonraker.py"`.

## MCP side
- ~/.claude.json mcpServers["3d-printer"]: PRINTER_TYPE=klipper, PRINTER_HOST=192.168.1.70, PRINTER_PORT=7125,
  SLICER_TYPE=orcaslicer, SLICER_PATH=~/.local/bin/orca-slicer (wrapper -> flatpak OrcaSlicer).
- Verified get_printer_status returns state ready.
- Print/temperature tools NOT tested (by design).

## Follow-up 2026-11-07 (after power cycle)
- Printer hung/needed power cycle at least twice (moonraker.log "Unsafe Shutdown Count" 1->3). Cause not found in logs.
  Kernel logged "Possible SYN flooding on port 8082": python http.server had listen backlog 5.
- Fix: /usr/data/printer_data/serve.py = ThreadingHTTPServer, request_queue_size=64. ctl script now uses it.
- Mainsail: /usr/data/www/mainsail/config.json "port" null -> 7125 (Mainsail otherwise talks to the page port 8081).
- Moonraker: [update_manager] enable_system_updates: False -> removes buildroot warning; PolKit warning also gone.
- Verified: 7125/8081/8082 = 200, 40-way concurrent burst OK, /websocket 101 from Mainsail origin, MCP get_printer_status ready.
- Boot hook /etc/init.d/S60moonraker confirmed working (servers came back after power cycle).
- Python upgrade: NOT recommended. Printer Python is Creality's bundled 3.8 (klippy-env + system), no compiler,
  GitHub unreachable, rootfs 97MB. Moonraker v0.10.0 works on 3.8; newer Moonraker needs 3.10.

## Pre-power-down prep (2026-11-07)
- MCP env: 3d-printer gets SLICER_PROFILE = K1 machine;process|PLA (Creality K1 0.4 nozzle, 0.16mm Optimal, Creality Generic PLA @K1).
  orcaslicer gets ORCA_PRINTER_URL=http://192.168.1.70:7125, ORCA_PRINTER_ID=creality-k1. Restart Claude Code to load.
- Tested STL -> G-code with 3d-printer slice_stl on a 20 mm cube (slicer = fork CLI via wrapper). Wrapper now passes
  --filesystem=/tmp so the sandboxed slicer can write MCP output dirs in host /tmp.
  confirm_temperatures: extruder 220, bed 55 (PLA). Output ~291 KB.
- Uploaded with upload_gcode print=false -> printed nothing. Test file deleted from printer afterwards.
- Printer gcodes folder holds ~150 prior jobs; DO NOT bulk delete.
- orcaslicer MCP get_printer_status works via ORCA_PRINTER_URL (idle, homed xyz).
- load_model works in fork. save_project NOT available: orcaslicer-mcp 0.1.19 has no such tool and fork mcp.14 lacks
  project-file tools (README says mcp.15). So the STL->3MF project step is not automated yet; the STL->G-code path does not need it.
- Test object removed from fork plate (delete_object takes object_id).
- Stray-filament assumption for filament_sensor_2 (nozzle_mcu PA10) per user. Not verified physically.
- Background sensor logger stopped.

## First print from the MCP (2026-11-08, plate 1 of the balance frame, 1 h 37 min, completed)
- Read-only state over HTTP works without the MCP: `GET http://192.168.1.70:7125/printer/objects/query?print_stats&heater_bed&extruder&filament_switch_sensor%20filament_sensor_2&bed_mesh&virtual_sdcard`. Gcode commands: `POST /printer/gcode/script?script=G28` (homed in a few seconds) and `BED_MESH_CALIBRATE` (over 2 minutes: the tool call goes to the background).
- `filament_sensor_2` reads detected with nothing loaded and with the spool loaded, so it does not tell the two apart; do not use it as the filament check.
- Bed mesh after the move to the balcony: three runs, the same steady 1.4 mm tilt front to back and almost none left to right. It repeats, so it is mechanical (bed not parallel to the gantry), not dust or noise. The stock `START_PRINT` (gcode_macro.cfg) runs CX_ROUGH_G28, ACCURATE_G28 and CX_PRINT_LEVELING_CALIBRATION itself, so every print re-levels; no separate mesh step is needed before a print.
- The Orca project built from loose STLs does NOT carry `balance.3mf`'s settings: `get_config` showed 2 walls, 15% infill, Generic PLA (bed 55). Apply the requirements with `set_config` (docs section 6 of `print_requirements.md`: 3 walls, 30%, 225/220 C, bed 60, tree supports, first-layer 30 mm/s) and re-slice before sending anything; the first slices of the session (5 h, 1 h 10 min) were at the wrong settings. At the right settings: plate 1 (8 parts) 1 h 36 min 36 g, gantry 3 h 58 min 70 g, plate 0 (9 parts) was 3 h 57 min at the wrong settings, base 3 h 25 min.
- Orca warns on every slice: bed temperature higher than the filament profile allows, and nozzle hardness lower than the profile requires. Both come from using the "Generic PLA @System" filament preset with a 60 C bed; harmless in this print.
- Flow: `save_gcode` then `upload_gcode` with `print=true` and `material=PLA` started the print; the call's `print_started: false` in its reply was wrong (the printer was printing seconds later), so check `print_stats.state`. A Monitor polling `print_stats` every 15 s caught the end (`complete`).
- Per-part mass from the G-code: sum the E moves between `EXCLUDE_OBJECT_START NAME=` and `EXCLUDE_OBJECT_END` times pi*(0.875 mm)^2*1.24 g/cm3 (the part masses sum to about 93% of the slicer's total, the rest is purge and supports). vane_holder: 0.93 g.

## 2026-11-09
- Total print time per Moonraker `server/history/totals`: 5805 s (1.61 h, one job) before tonight; user rule: when it reaches 300 h, ask the user to re-run the printer's equipment self-test.
- Bed mesh re-probed (G28 then BED_MESH_CALIBRATE, no heating): front row +1.14 mm to back row -0.28 mm, still a front-to-back tilt of about 1.4 mm. Which end is physically low is still unconfirmed.
- Do not park the head over the plate and then heat: after G28 and a mesh the nozzle sits at X110 Y110; move it to a corner (G1 X10 Y210) and lower the bed (G1 Z120) before M104, or filament oozes onto the plate.
- The K1 dropped off the network while idle at 225 C (no ping, no ports) and came back after the user reconnected its Wi-Fi on the touchscreen; WSL could reach it again then. A hot idle nozzle with no connection is a safety item: ask the user to check it.
- Upload and start without the MCP: `curl -F file=@x.gcode -F print=true http://192.168.1.70:7125/server/files/upload` returned `print_started: true` and the print began.

## 2026-11-10
- Print hours: Moonraker's `server/history/totals` undercounts (1.61 h, then 2.85 h after the 2026-11-09 evening print). The touchscreen counter showed 131 h on 2026-08-06, and more has been printed since; the touchscreen total is the one the 300 h self-test rule uses, and only the user can read it.
- Pre-sliced plate G-code lives in `~/.orcaslicer-mcp/gcode/` (`balance_p0_post_nn`, `balance_p1_posts_np_pn_pp`, `balance_p2_base`, `balance_p3_gantry`, `balance_p4_strip_guide`). `save_gcode` records `model_name` as the first object in the project, not the plate's parts; read `EXCLUDE_OBJECT_DEFINE` lines in the file instead.
- Orca MCP plate workflow that worked (mcp.14): `delete_object` for printed parts, `load_model` the 3MF, `add_plate(select=false)`, `move_object_to_plate` (lands at the plate centre), `transform_object translate` to space parts, `select_plate`, `slice_and_wait`, `save_gcode`. Plates in `list_plates` are laid out on a grid with 264 mm pitch; object offsets in `list_objects` use global coordinates.
- Session procedure: `print-session-runbook.md` (this folder's parent).

## 2026-11-11
- The K1 has no camera usable from WSL: `server/webcams/list` is empty and ports 8080 and 4408 are closed; the `3d-printer` MCP `camera_snapshot` cannot help (Klipper type has no snapshot URL). Visual checks are the user's, with a clock time each.
- From cold and unhomed, `G1` moves are refused: run `G28` first (safe cold), then `G90`, `G1 Z120 F600`, `G1 X10 Y210 F6000`, then `M104 S225`. Extruding 80 mm at 150-200 mm/min through the hot nozzle at the rear-left drops a strand onto the plate corner: the user lifts it off before the print.
- Upload-and-start with curl worked again (`print_started: true`; `print_stats.state` = `printing`). The first minutes show nozzle 135 °C and bed warming (the printer's own levelling) with `print_duration` 0; G-code `progress` is by file position, not time.
- Wi-Fi: repeated drops 7:19-7:50, none 7:50-8:52 then stable (see the repo's `docs/kb/printing_state.md`). The print continued on the printer through every drop.
- Print hours: `server/history/totals` still 2.85 h before today's gantry (10268 s).

## Bed-mesh reading convention (2026-11-11, from Klipper's `bed_mesh.py`, upstream master)
- `probed_matrix` row 0 is the minimum Y (the front on this printer); rows climb in Y, columns in X. A stored value is the probed Z minus the reference (`z_pos = result[2] - z_offset`); a positive value means the bed surface is lower than the reference there (the toolhead is raised by the value at that point). Klipper's docs do not state either point; the source does. Creality's fork is not checked for changes.
- Reading of 2026-11-10 (front row +1.14 mm, back row -0.28 mm): the front edge is the low end, by about 1.4 mm. The mesh compensates it on every print; no bed-screw step unless a first layer shows a front-to-back squish gradient.

## 2026-11-12 findings (read-only SSH during a print; open-torsion-balance session)
- `.env` format is `KEY value` separated by a space, not `KEY=value`: read it with `awk '$1=="CREALITY_ROOT_PASSWORD"{print $2}'`; an askpass script that does this works with `SSH_ASKPASS_REQUIRE=force`. Never print the key lines (an awk that printed the whole line leaked the password into a chat once; the user was told).
- No print-hours total exists on the printer: `/usr/data/creality/userdata/history/print_history_record.json` is a rolling list of 50 jobs (dateTime, filename, `usagetime` s, `printfinish`); today it holds 2026-07-19 to 2026-11-12, 31.7 h, 43 of 50 finished, so it undercounts the touchscreen's 131 h of 2026-08-06; Moonraker's `server/history/totals` counts only its own jobs (7.97 h on 2026-11-11). The touchscreen stays the source for the 300 h self-test. `/usr/data/creality/userdata/config/*.json` (system_config, user_print_refer, current_work_info, print_para_config, ...) hold no counter.
- Wi-Fi: chip AP6212a/BCM43438 (2.4 GHz), `/proc/net/wireless` link 48, level -62 dBm (fair) with the balcony door shut; `machine/proc_stats` wlan0 rx_drop 59, no errors; Moonraker's websocket closes on 2026-11-11 (06:42, 07:52, 10:24-25, 11:22) are client disconnects with no network error lines. No evidence of printer-side dropouts in the logs; no touchscreen signal reading needed.
- START_PRINT: `CX_ROUGH_G28`, `CX_NOZZLE_CLEAR`, `ACCURATE_G28`, `CX_PRINT_LEVELING_CALIBRATION` and `CX_PRINT_DRAW_ONE_LINE` are Python (`custom_macro.py`), not in `gcode_macro.cfg`. Observed: the full start heats only to about 135-140 C (homing) and the nozzle sits at the purge line (front right) or the wipe area, never hot over the plate centre. Fast-start failure after a power-on: see open-torsion-balance `kb/printing_state.md`.
- Config files are readable over Moonraker: `GET /server/files/config/printer.cfg` and `gcode_macro.cfg`; `GET /server/files/logs/klippy.log`.

## 2026-11-14 findings (balance print session)
- **Macros:** the printer's `gcode_macro.cfg` is readable read-only through Moonraker (`GET /server/files/config/gcode_macro.cfg`; root `config` also holds `.printer.cfg` and dated copies). `START_PRINT` (line about 382): with `prepare` 0 it runs `PRINT_PREPARE_CLEAR`, `CX_ROUGH_G28`, `CX_NOZZLE_CLEAR`, `ACCURATE_G28`, `CX_PRINT_LEVELING_CALIBRATION`; with `prepare` 1 (set by `PRINT_PREPARED`) it skips them; both run `CX_PRINT_DRAW_ONE_LINE` last. Coordinates of the clear and the purge line are in the printer's Python, not read.
- **Two purge areas on the plate** (user's observation): a long strip at the side and a small spot at the top middle, both always carrying purge material; most likely the purge line (every start) and the nozzle clear (normal start only). Keep clear of both.
- **Fast start worked twice in a row** (strips, lid strips) after one normal start: `M140 S60`, `M104 S225`, `G28`, check `bed_mesh` profile `default`, `M190 S60`, `M109 S225`, `PRINT_PREPARED`, upload with `print=true`; about 2 min of prep. The first print after switching on took about 8-9 min from start to first extrusion with the nozzle at 135 C during the rough homing.
- **Heaters:** the end-of-print routine turns both heaters off itself (targets read 0 at completion); the bed cools about 2.5-2.7 C/min on the balcony (11 C air): 59 C at the finish to under 40 C in about 8-9 min. Hotend idle after loading was left at park position; park at about X200 Y110 next time (the user finds the rear-left corner awkward for hand feeding).
- **Loading:** the user seats the strand by hand through the extruder entrance with the feeder lever held and the nozzle at 225 C, then `M83`, `G1 E40 F150`, `G1 E40 F200`; the filament sensor reads False until the strand is in. Spools sit in a sealed freezer bag on a roller; the strand feeds through the bag.
- **Totals:** 11 jobs, 12.03 h after the 2026-11-14 morning; no errors in 3 prints. Moonraker's monitor query used: `print_stats`, `extruder`, `heater_bed`, `display_status` every 15 s (Monitor expires after 30 min; its first line after each re-arm is a state read, not news).


## 2026-11-15 (Sunday window)
- Black-to-red filament swap needed about 110 mm of push at 225 C (80 mm still left mostly black, 110 mm cleared it); the cleared black strand falls on the plate and the user removes it before the start. Load at 16:09 (G28, G90, G1 Z120, G1 X200 Y110, M104 S225; 225 C in about 2 min), upload at 16:14:58, finish 17:37 for a 72-min file on the normal start; Moonraker totals 12 jobs, 14.06 h. A Monitor poll of `print_stats` every 15 s re-armed every 30 min worked; the first event after each re-arm is just the current state.

## Session of 2026-11-21/22 (textured PEI, cold balcony): K1 facts learned
- The plate is a textured PEI "A Plate" (Creality). A plate that is lifted off and put back must be re-meshed warm before printing: a badly seated edge showed as one mesh column +0.7 to +1.5 mm above its neighbours (spread 2.78 mm instead of the usual 1.5 mm front-to-back tilt) and the first layer drifted thread-thin. Sequence that worked: `M140 S60`, `G28`, `M190 S60`, `G4 P60000`, `BED_MESH_CALIBRATE` (about 3 min), read `bed_mesh.probed_matrix`, then `G90`, `G1 Z120 F600`, `G1 X10 Y210 F6000`, `M104 S225`, `M109 S225`, `PRINT_PREPARED`, upload with `print=true` (fast start).
- A pause (`POST /printer/print/pause`) parks the head at X219 Y113 Z49 and drops the nozzle target to 140 C; parts that were cleared cannot resume: cancel (`/printer/print/cancel`). G-code posted through `/printer/gcode/script` returns `ok` immediately while moves (extrusions) are still queued; check the extruder `position` field of `toolhead` (4th value) or wait.
- Loading: with no filament left in the nozzle, 60 mm of push produced no visible blob (the first grey out was mixed with residual black); park the head at X10 Y210 (outside the print area) before any test extrusion so a blob lands off the plate.
- Cold: failures at 4 C (balcony, base 218 x 218 mm), success at 8 C with 148 x 150 mm plates. User's rule: no printing below 8 C.
- Print time on these plates: the file-position `progress` lags (71 % at 59.7 min of 61.7 min).

## Session of 2026-11-25 (balcony, 21 C ambient at power-on; user-announced print day)
- Power-on state read before anything hot: Klipper ready, standby, bed 21.0 C, nozzle 21.8 C, targets 0; Moonraker totals 17 jobs, 15.95 h (becoming 19 jobs, 17.7 h after two grey wall plates). Load, start and warm re-mesh sequences that worked, and the clock-time lessons, are in `docs/print-session-runbook.md` section I. Orca MCP: the `enclosure_walls` project kept its unsaved edits (3 walls, 20 % infill, 225/220 C, bed 60) across `delete_object`/`load_model`, so each next plate was just load, rotate, `slice_and_wait`, `save_gcode`. Wall plates: `py_a` `rotate [-90,0,0]` 1 h 3 min, `px_b` (2 x 100 x 150) `rotate [0,90,0]` 44 min 51 s; both with only an `internal_bridge` role and bottom_surface 20-21 %.
- Warm re-mesh after replacing the plate: spread 1.56 mm, columns 0.09-0.18 mm mean (clean); `PRINT_PREPARED` then upload `print=true` started the print with the nozzle already at 227 C.

- 2026-11-29: after the user switches the K1 on, `curl` to Moonraker (7125) stayed silent for about a minute although the Wi-Fi came up; ping answered a little later and then `server/info` returned 200. Cold state read: `standby`, bed 20.5 C, nozzle 21.2 C, `idle_timeout` Ready, unhomed. Totals on that day: 25 jobs, `total_print_time` 96 242 s (26.7 h) since Moonraker's install.

- 2026-12-05: G28 sets the nozzle target to 135 C and leaves the nozzle touching the plate. An `M104 S225` posted while homing is still running is overridden (target stayed 135; nozzle cooled to 169 C); send `M109 S225` after homing ends. For a colour purge raise the head (`G1 Z60 F600`) so the strand is visible. Fast start after a normal start in the same boot (`M140 S60`, wait, `PRINT_PREPARED`, upload `print=true`) worked. Details: `docs/print-session-runbook.md`.
