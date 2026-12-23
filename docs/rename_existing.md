# Rename Existing (rename_existing.cfg)

The `rename_existing.cfg` safely overrides Klipper built-in commands by renaming them and providing wrapper macros. This allows plugins to hook into standard G-code commands without conflicts.

## Affected Commands

| Macro | Purpose |
| --- | --- |
| `M0` | Alias for Marlin-style "Unconditional stop" |
| `M18` | Turn off motors and set `STATUS_OFF` |
| `M84` | Turn off motors and set `STATUS_OFF` (alias for `M18`) |
| `M205` | Alias for Marlin-style "Set Advanced Settings" |
| `M226` | Alias for Marlin-style "Wait for Pin State" |
| `M109` | Add support for `STATUS_MACROS` and `SET_DISPLAY_TEXT`; waits differently from stock, see [below](#m109-and-m190-wait-behaviour) |
| `M190` | Add support for `STATUS_MACROS` and `SET_DISPLAY_TEXT`; waits differently from stock, see [below](#m109-and-m190-wait-behaviour) |
| `SET_HEATER_TEMPERATURE` | Add support for `STATUS_MACROS` and `SET_DISPLAY_TEXT` |
| `TURN_OFF_HEATERS` | Add support for `STATUS_MACROS` |
| `M117` | Override the default M117 command to echo the message to the console. |
| `SET_DISPLAY_TEXT` | Cancels any pending `clear_display` timer before setting the text, so a message armed for clearing earlier cannot wipe a newer one. Requires `[display_status]` (provided by `mainsail.cfg`/`fluidd.cfg`). |

> **Note**:
>
> This file is automatically included and requires no additional configuration. All original commands remain available with underscore prefix if you need to call them directly.

## M109 and M190 wait behaviour

The overrides do not call the stock commands. They set the target with `M104` / `M140` and then
wait with `TEMPERATURE_WAIT MINIMUM=<target> MAXIMUM=<target + 1>`. This comes from
[Replace M109/M190 With TEMPERATURE_WAIT](https://ellis3dp.com/Print-Tuning-Guide/articles/useful_macros/replace_m109_m190_with_temp_wait.html)
in Ellis' Print Tuning Guide. Its purpose is to continue as soon as the temperature is reached,
where stock Klipper waits for it to stabilise. The wait therefore ends differently from stock:

| | Stock (PID heater) | These overrides |
| --- | --- | --- |
| Accepted temperature | Within 1 °C either side of the target | From the target to 1 °C above it |
| Rate of change | Must also be changing slower than 0.1 °C/s | Not checked |
| Reading used | Smoothed temperature | Current sensor reading |

In practice:

- The wait ends as soon as the reading enters the 1 °C window, even while it is still rising, so
  it can end earlier than stock on the way up.
- A reading just below the target (259.5 °C for `M109 S260`) ends the stock wait but not this one.
- After an overshoot both hold until the reading falls back below target + 1 °C. A heater that
  overshoots and settles slowly therefore delays the print start; retune its PID.
- `S0` sets the target and does not wait.

The original commands remain available as `M109.1` and `M190.1`.

The filament macros (`LOAD_FILAMENT`, `UNLOAD_FILAMENT`, `PURGE_FILAMENT`) do not use `M109`. They
only wait until the hotend is hot enough to extrude; see `_FILAMENT_HEAT_WAIT` in
[filament_management.md](filament_management.md).
