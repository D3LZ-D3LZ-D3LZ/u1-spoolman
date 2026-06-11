# u1-spoolman

Per-lane [Spoolman](https://github.com/Donkie/Spoolman) filament tracking for the
**Snapmaker U1** running the
[paxx12 Extended Firmware](https://github.com/paxx12/SnapmakerU1-Extended-Firmware)
(AFC-Lite).

The stock firmware doesn't integrate AFC-Lite with Spoolman yet (it's "planned
for future release" — `SET_SPOOL_ID`/`SET_WEIGHT` just raise errors). This is a
small Klipper-macro bridge that wires the two together, so Spoolman tracks
filament usage **per lane**, automatically, during multi-material prints.

## What it does

- **Assign spools to lanes** (`SET_SPOOL_ID LANE=E1 SPOOL_ID=14`) — drive it from the AFC UI.
- **Automatic activation during printing** — on each tool change, the spool for
  whichever lane is mapped to that tool is activated in Spoolman.
- **Handles dynamic lane↔tool remapping** — if the printer maps lane E3 → tool T0,
  the T0 wrapper activates E3's spool.
- **Clears the active spool when idle**, and **persists lane assignments across reboots**.

See [`SPOOLMAN_CHANGES.md`](SPOOLMAN_CHANGES.md) for the full design, data flow,
and rationale.

## Requirements

- Snapmaker U1 with the paxx12 Extended Firmware and SSH/file access.
- A running Spoolman instance reachable from the printer.

## Install

All custom config goes under `extended/` so it **survives firmware updates**
(the firmware auto-includes `extended/klipper/*.cfg` and `extended/moonraker/*.cfg`).
Don't add includes to `printer.cfg` — updates reset it.

1. **Moonraker → Spoolman server.** Copy
   [`config/extended/moonraker/spoolman.cfg`](config/extended/moonraker/spoolman.cfg)
   to your printer's `~/printer_data/config/extended/moonraker/spoolman.cfg` and
   set your Spoolman URL:
   ```ini
   [spoolman]
   server: http://<your-spoolman-ip>:8000
   sync_rate: 5
   ```

2. **The engine.** Copy
   [`config/extended/klipper/spoolman_multi_tool.cfg`](config/extended/klipper/spoolman_multi_tool.cfg)
   to `~/printer_data/config/extended/klipper/`.

3. **Disable the stock single-spool macro.** Replace your
   `~/printer_data/config/extended/klipper/spoolman.cfg` with
   [`config/extended/klipper/spoolman.cfg`](config/extended/klipper/spoolman.cfg)
   (a comment stub) so it doesn't conflict.

4. **Bridge AFC → Spoolman.** Edit your `extended/klipper/afc.cfg` and replace the
   stock error-raising `SET_SPOOL_ID` and `SET_WEIGHT` macros with the versions in
   [`config/afc-spoolman-bridge.cfg`](config/afc-spoolman-bridge.cfg). (This must be
   an in-place edit — Klipper errors on duplicate `gcode_macro` sections.)

5. `FIRMWARE_RESTART`, then test:
   ```
   SET_SPOOL_ID LANE=E0 SPOOL_ID=1
   ```
   It should respond `Spool 1 assigned to lane E0` (not an error). Assign your
   spools in the AFC UI and print — Spoolman will track usage per lane.

## Notes & limitations

- Spool assignment is **per-lane, not per-tool** (the printer remaps lanes to tools).
- The AFC lane's `spool_id` in debug JSON stays `null` — an AFC-Lite limitation;
  tracking is handled via the `_SPOOLMAN_LANES` macro instead.
- When AFC-Lite gains native Spoolman support, this bridge can be removed.

## Credits

The engine is based on
[unlucio's U1-klipper-configs](https://github.com/unlucio/U1-klipper-configs/tree/main/spoolman),
reworked for lane-based tracking.
