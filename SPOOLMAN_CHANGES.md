# Spoolman Integration for Snapmaker U1 Extended Firmware

## Overview

The stock Extended Firmware (AFC-Lite) does not support Spoolman integration — it's listed as "planned for future release". The `SET_SPOOL_ID` and `SET_WEIGHT` macros in the original `afc.cfg` intentionally raise errors to block usage.

These changes add full Spoolman filament usage tracking by bridging the AFC lane system with Moonraker's Spoolman service.

## What This Achieves

- **Assign spools to lanes** via the AFC UI (one place to manage everything)
- **Automatic spool activation** during printing — when the printer does a tool change, the correct spool is activated in Spoolman based on which lane is mapped to that tool
- **Dynamic lane-to-tool remapping support** — if the printer remaps lane E3 to tool T0, the T0 wrapper activates E3's spool (not T0's)
- **No active spool when idle** — active spool is cleared when printing stops
- **Persistence across reboots** — lane spool assignments saved to `variables.cfg`

## Prerequisites

- Spoolman instance running and accessible (e.g. `http://<your-spoolman-ip>:8000`)
- Moonraker spoolman config in `extended/moonraker/spoolman.cfg`:
  ```
  [spoolman]
  server: http://<spoolman-ip>:<port>
  sync_rate: 5
  ```
- `spoolman_multi_tool.cfg` placed in `config/extended/klipper/` so it is
  auto-loaded by the firmware's existing `[include extended/klipper/*.cfg]`
  directive. **Do not** rely on a manual `[include custom/...]` line in
  `printer.cfg` — see "Firmware-update safety" below.

## Files Changed

### 1. `config/extended/klipper/afc.cfg`

**Original (stock firmware):**
```ini
[gcode_macro SET_SPOOL_ID]
gcode:
    { action_raise_error("SET_SPOOL_ID is not supported.") }

[gcode_macro SET_WEIGHT]
gcode:
    { action_raise_error("SET_WEIGHT is not supported.") }
```

**Modified:**
```ini
[gcode_macro SET_SPOOL_ID]
gcode:
    {% if params.SPOOL_ID is defined %}
        {% set spool_id = params.SPOOL_ID|int %}
        {% set lane = params.LANE|default('E0') %}
        {% set var_name = lane|lower ~ '_spool_id' %}
        SET_GCODE_VARIABLE MACRO=_SPOOLMAN_LANES VARIABLE={var_name} VALUE={spool_id}
        UPDATE_DELAYED_GCODE ID=_SAVE_SPOOL_LANES DURATION=0.1
        RESPOND PREFIX="info" MSG="Spool {spool_id} assigned to lane {lane}"
    {% else %}
        {action_respond_info("Usage: SET_SPOOL_ID SPOOL_ID=<id> [LANE=<lane>]")}
    {% endif %}

[gcode_macro SET_WEIGHT]
gcode:
    RESPOND PREFIX="info" MSG="Weight tracking is managed by Spoolman"
```

**What changed:** `SET_SPOOL_ID` now stores the spool ID on the lane (via `_SPOOLMAN_LANES` macro) and persists it to disk. `SET_WEIGHT` returns an info message instead of an error. All other macros in `afc.cfg` are unchanged.

### 2. `config/extended/klipper/spoolman.cfg`

**Original (stock firmware):**
```ini
[gcode_macro SET_SPOOL_ID]
gcode:
    {% if params.SPOOL_ID %}
        {% set spool_id = params.SPOOL_ID|int %}
        {% set lane = params.LANE|default('E0') %}
        {action_call_remote_method("spoolman_set_active_spool", spool_id=spool_id)}
        {action_respond_info("Spool ID {0} set for lane {1}".format(spool_id, lane))}
    {% else %}
        {action_respond_info("Usage: SET_SPOOL_ID SPOOL_ID=<id> [LANE=<lane>]")}
    {% endif %}
```

**Modified:**
```
# Spoolman single-spool macro disabled - using spoolman_multi_tool.cfg instead
# which provides per-tool spool tracking via T0/T1/T2/T3 macro wrappers
```

**What changed:** Removed the conflicting `SET_SPOOL_ID` macro. This file's version would conflict with the one in `afc.cfg` and didn't support per-lane tracking.

### 3. `config/extended/klipper/spoolman_multi_tool.cfg` (new file)

> **Location note:** This file lives in `extended/klipper/` (not `custom/`) so it
> is picked up automatically by the firmware's `[include extended/klipper/*.cfg]`
> glob and survives firmware updates. See "Firmware-update safety" below.


Based on [unlucio's U1-klipper-configs](https://github.com/unlucio/U1-klipper-configs/blob/main/spoolman/README.md), heavily modified for lane-based tracking.

**Key components:**

| Component | Purpose |
|-----------|---------|
| `_SPOOLMAN_LANES` | Stores spool IDs per lane (E0-E3) |
| `_SPOOLMAN_CFG` | Tracks print state (printing vs idle) |
| `SET_ACTIVE_SPOOL` | Tells Moonraker/Spoolman which spool is active |
| `CLEAR_ACTIVE_SPOOL` | Clears the active spool in Spoolman |
| `_SAVE_SPOOL_LANES` | Persists lane assignments to `variables.cfg` |
| `_RESTORE_SPOOL_LANES` | Restores lane assignments on boot, clears active spool |
| `_SPOOLMAN_PRINT_MONITOR` | Polls print state every 2s, clears spool when printing stops |
| `_ACTIVATE_TOOL_SPOOL` | Looks up which lane maps to a tool, activates that lane's spool |
| `T0-T3` wrappers | On tool change, call `_ACTIVATE_TOOL_SPOOL` then pass through |

## How It Works

```
Boot:
  _RESTORE_SPOOL_LANES → loads E0-E3 spool IDs from variables.cfg
                        → clears active spool (idle)

AFC UI assigns spool:
  SET_SPOOL_ID LANE=E1 SPOOL_ID=14 → stores on _SPOOLMAN_LANES
                                    → saves to variables.cfg

Print starts (slicer sends T2):
  T2 macro wrapper → _ACTIVATE_TOOL_SPOOL TOOL=T2
                    → finds which lane has map==T2 (e.g. E2)
                    → gets E2's spool ID from _SPOOLMAN_LANES
                    → SET_ACTIVE_SPOOL ID={spool_id}
                    → Spoolman tracks usage against correct spool

Tool change during print (T0):
  T0 macro wrapper → same lookup, activates the lane mapped to T0

Print ends:
  _SPOOLMAN_PRINT_MONITOR detects state != 'printing'
                          → CLEAR_ACTIVE_SPOOL
```

## Firmware-update safety

**Firmware updates overwrite the top-level config files** — `printer.cfg`,
`moonraker.conf`, `fluidd.cfg`, `factory*.cfg` are all reset to firmware
defaults. They do **not** touch files under `extended/klipper/`,
`extended/moonraker/`, or `extended/extended2.cfg`.

This is exactly what broke the integration after the 2026-06 update: the old
setup relied on a hand-added `[include custom/spoolman_multi_tool.cfg]` line in
`printer.cfg`, and the update erased it (along with `[include
moonraker_obico_macros.cfg]`). The bridge in `afc.cfg` survived (it's in
`extended/klipper/`), but the engine it depends on was no longer loaded, so
`SET_SPOOL_ID` and the `T0–T3` wrappers silently stopped working.

**The fix / rule:** keep all custom Klipper config inside `extended/klipper/`
(and Moonraker config inside `extended/moonraker/`). Never depend on edits to
`printer.cfg` — anything there is temporary. After any firmware update, the
Spoolman files need no action; only verify the integration still loads
(`SET_SPOOL_ID LANE=E0 SPOOL_ID=<n>` should respond, not error).

Saved lane assignments persist in `variables.cfg` (`e0__spool_id` … `e3__spool_id`)
and are restored on boot by `_RESTORE_SPOOL_LANES`, so updates don't lose them.

## Important Notes

- **Spool assignment is per-lane, not per-tool** — because the printer dynamically remaps lanes to tools
- **AFC lane `spool_id` in debug JSON will remain `null`** — this is an AFC-Lite limitation; it doesn't have a setter for this property. Tracking works through `_SPOOLMAN_LANES` instead
- **`rename_existing` only works on built-in Klipper commands** (T0-T3) in this firmware, not on custom macros (PRINT_START, PRINT_END, CANCEL_PRINT)
- **After deploying, reassign spools** in the AFC UI since the storage format changed
- When AFC-Lite adds native Spoolman support in a future firmware update, these modifications can be removed
