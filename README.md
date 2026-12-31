# Klipper Filament Sync — unified 2.0.7

One filament-metadata integration for standard Klipper and RatOS. It adds the
filament controls to Mainsail and, when installed, KlipperScreen; synchronizes
material, color, nozzle temperature, and bed temperature with Moonraker
`lane_data`; and retains tool mapping for multi-tool printers while disabling it
for single-tool printers.

The Mainsail frontend is based on official Mainsail 2.20.0 and compiled by
GitHub Actions. Printer hosts download the tested frontend through Moonraker—no
Node.js, npm, Vite, TypeScript compilation, or frontend source cache runs on a
printer.

## Install

Run as the normal printer user while the printer is idle:

```bash
cd ~ && \
curl -fL 'https://github.com/maevebaksa/Klipper-Filament-Sync/releases/download/v2.20.0%2Bfs.2.0.7/filament-sync-unified-2.0.7.tar.gz' -o filament-sync-unified-2.0.7.tar.gz && \
tar -xzf filament-sync-unified-2.0.7.tar.gz && \
bash filament-sync-unified-2.0.7/install.sh --with-updates
```

Run `RESTART` in Mainsail, then hard-refresh the browser. Verify with:

```bash
~/printer_data/config/tool-filament-sync/verify.sh
```

The installer detects RatOS from its native load/unload macro files and selects
the matching integration. It preserves `config.json`, RatOS-generated files,
PID and other data below Klipper's `SAVE_CONFIG` boundary, and the currently
configured physical-tool count. It uses the current account's real home path,
including renamed printer users.

## Updates

Installation creates two Moonraker entries as applicable:

- The existing Mainsail updater is redirected to this repository's compiled
  releases while retaining its updater name and `persistent_files`.
- **filament-sync-panel** tracks only our KlipperScreen panel and menu from
  `~/Klipper-Filament-Sync`. It does not update upstream KlipperScreen.

The small scheduler checks about every six hours, with startup delay and jitter.
It installs at most one UI update per run and requires Klipper ready, print state
idle/complete/cancelled, `idle_timeout` Idle, every heater target zero, and
Moonraker's updater idle. Invalid, dirty, modified, anomalous, unknown, failed,
or downgrade candidates are skipped. It never requests Klipper, firmware,
RatOS Core, operating-system, or full-system updates.

GitHub checks official stable Mainsail every six hours. A new frontend is
published only after the patch applies cleanly and Mainsail lint, unit tests,
TypeScript checking, production compilation, archive validation, installer
tests, and checksums pass. If a future Mainsail release is incompatible, the
last successful release remains installed.

Inspect automatic checks with:

```bash
systemctl status filament-sync-auto-update.timer --no-pager
journalctl -u filament-sync-auto-update.service -n 60 --no-pager
```

To disable automatic checks, run
`sudo systemctl disable --now filament-sync-auto-update.timer`.
Manual Moonraker updates remain available.

Installation automatically disables the old local frontend compiler and moves
its cache outside Moonraker's watched configuration folder, resolving the
reboot compilation and overlapping-watch warning.

## Filament behavior

- `SET_TOOL_FILAMENT` stores material, color, nozzle temperature, and bed
  temperature for each physical tool.
- `FILAMENT_SYNC_STATUS` reports the saved metadata.
- RatOS installations retain native sensor callbacks and private motion
  routines; public load/unload entry points use the saved filament temperature
  when `TEMP` is omitted.
- Supported standard Orbiter configurations receive the corresponding saved
  temperature integration.
- KlipperScreen's panel is loaded from the independently updated plugin checkout
  and reapplied when KlipperScreen starts.
- Mainsail preserves the Drake tool-mapping workflow on toolchangers and avoids
  presenting tool mapping for one-filament machines.

## Axiscope calibration through OctoEverywhere

**Tool calibration** uses the printer's configured Axiscope backend. Mainsail
shows one navigation entry when either `[axiscope_idex]` or `[axiscope]` is
configured. With neither backend the entry stays hidden.

### FlashForge Creator Pro 2 (IDEX)

1. Install the [FFCP2 Axiscope backend](https://github.com/maevebaksa/Axiscope/blob/main/INSTALL-FFCP2.md)
   and restart Klipper. Use `[axiscope_idex]` only. The installer can migrate the
   old CXC switch monitor. Update both projects for automatic travel.
2. Add the CXC V2 as an enabled webcam in Mainsail using a relative MJPEG
   stream path such as `/webcam2/?action=stream` if that is its Crowsnest route.
   Use the normal Mainsail page locally or through OctoEverywhere. The integrated
   panel uses the Mainsail camera renderer and Moonraker socket. It does not load
   a separate HTML page or open a port.
3. Home with the CXC off the bed. Select T0 and raise Z in the dashboard.
   Secure the CXC where both nozzles can reach it. Verify travel and parking
   clearance before recording Z. Open **Tool calibration** and select the camera.
4. For automatic travel, configure all seven coordinates in cxc.cfg as described
   in the backend guide. Use **Use configured positions** and test the switch
   open, pressed and open. With hands clear, move T0 to the camera. Fine center
   each nozzle and capture T0 then T1. Confirming the second capture runs both
   Z measurements and returns to T0. With `auto_save: True` this also saves
   valid XYZ offsets and restarts Klipper. Remove the CXC before rehoming.
5. Without configured positions, continue manually. Read the switch released, pressed by hand and released again. Clear your
   hands before motion. Use the crosshair to center each nozzle manually.
   Jog moves do not stop on contact. Raise to clearance before travel, approach
   the switch with a small visible gap and confirm the two Z taps per tool.
6. Raise to clearance, select T0 and verify T1's proposed XYZ corrections.
   Saving restarts Klipper. Remove the CXC before rehoming. Refresh or reconnect
   only reads the active session. Discard to change cameras during calibration.

After updating Axiscope, camera focus and travel Z can be equal. The idle
Tool calibration page also offers **Bed leveling · T0** for the configured
bed screws. Remove the CXC first. These moves position the nozzle for manual
adjustment. Begin at the default 1 mm check height and verify clearance before
selecting a closer height. Use **Lift clear** to finish.

### Toolchanger with SexBall

The toolchanger panel requires `[axiscope]`. It uses Mainsail's existing Moonraker connection and camera renderer,
including the nozzle crosshair, instead of opening the Axiscope port-3000 UI.
Your filament controls and Sarah's tool mapping remain included.

1. Install/update [the automatic Axiscope backend](https://github.com/maevebaksa/Axiscope)
   and restart Klipper. Keep only `[axiscope]`, without `[tools_calibrate]`.
2. In Settings → Webcams, add/select the alignment camera using its actual
   relative nginx stream path (for example `/webcam2/?action=stream`). The
   example assumes that camera is already proxied at `/webcam2/`; this release
   does not invent or change webcam routes. MJPEG is suitable for remote access.
3. Home XYZ, perform normal leveling, clear bed mesh and select physical T0.
   Use the movement controls to center its nozzle on the crosshair at a
   noncontact inspection height, then **Capture T0 camera position**.
4. Choose **Calibrate XY**, then visually verify each tool and confirm alignment.
   The final confirmation writes XY offsets through Klipper `SAVE_CONFIG` and
   restarts Klipper. Z offsets remain unchanged. **Discard calibration** drops
   pending measurements without updating tool offsets.

Open the normal Mainsail page through your existing OctoEverywhere connection.
The calibration page uses that authenticated connection, without requiring
remote access to port 3000. The camera must use a stream path that works through
that connection; private LAN IP URLs cannot be reached from a remote browser.
This release was tested with a simulated Moonraker transport, not a live
OctoEverywhere tunnel or a physical printer.

### Camera exceeds safe height

`safe_z` is an absolute raw carriage Z travel height in millimetres. It must be
at or above the camera inspection height for every tool (including tool Z offset
differences) and clear every obstacle along the transit path. The earlier
`safe_z: 20` example is not a measured clearance. If the camera reference is Z50,
for example, a verified `safe_z: 60` may be suitable if it is within machine
limits. Save the config, restart Klipper and recapture T0. The page shows the
configured travel height and camera coordinates; an insufficient height is
explained before probing. No height is raised automatically.

Refreshing the page or reconnecting restores pending camera checks and the selected
camera. **Refresh calibration status** retries a read-only status query. If
Confirm is disabled, the hint explains the missing requirement; when needed,
use **Move Tn to camera** and visually recheck.

With the latest Axiscope backend, nonreference tools also have **X/Y ±0.05 mm**
camera adjustments. Use these only to correct a visible residual, then inspect
and confirm. The corrected pending XY offsets save with the final confirmation;
Z is preserved. T0 must be recaptured after discarding the run rather than
trimmed. A browser refresh preserves the run; restarting Klipper discards
unsaved measurements. Update both Axiscope and this frontend for these controls.

## Credits

Special thanks to **Sarah** for
the original Mainsail toolchanger and tool-mapping work that this integration
builds upon.

This project also relies on Klipper by Kevin O'Connor and contributors,
Moonraker by Eric Callahan and contributors, and Mainsail by the Mainsail crew.

## Validation and source

GitHub Actions checks the installer, update logic, frontend lint, unit tests,
TypeScript, production compilation and release archives before publishing.
The IDEX tests cover backend selection, travel guards, tool matching and
reconnect behavior. See `BUILD-STATUS.md` and the release assets for exact source identities.

- [Source repository](https://github.com/maevebaksa/Klipper-Filament-Sync)
- [Latest release](https://github.com/maevebaksa/Klipper-Filament-Sync/releases/latest)
- [Moonraker update-manager configuration](https://moonraker.readthedocs.io/en/latest/configuration/#update-manager)
