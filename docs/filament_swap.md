# Filament Swap (filament_swap.cfg)

The `filament_swap.cfg` file assists a manual filament change on an idle printer. It starts when
filament enters an upstream sensor, and uses `action:prompt` dialogs, so it works from
KlipperScreen, Mainsail and Fluidd.

## What happens

1. Filament enters the upstream sensor (the BTT SFS switch in
   [filament_sensors.cfg](filament_sensors.md)). `_FILAMENT_INSERT_PREPARE` homes if needed, moves
   to the purge position and, if the hotend is off, sets it to `min_extrude_temp + 5` without
   waiting. Nothing happens during a print or pause, or if the toolhead sensor already sees
   filament. Without AFC the same starts when filament reaches a toolhead sensor that calls
   `_AUTO_LOAD_FILAMENT` while the hotend is too cold to extrude, for example after an unload
   that left the filament in the upstream sensor.
2. The material is chosen, the filament is loaded and the old material is purged. How depends on
   whether AFC is installed.

A prompt asks which material was inserted. Each button sets that material's temperature;
**Custom temp** offers a grid of temperatures instead.

### Without AFC

1. The buttons come from `variable_materials`. **Skip** ends the swap and leaves the printer as
   it is.
2. `_AUTO_LOAD_FILAMENT` waits for the chosen temperature and feeds the filament to the nozzle. It
   does not matter whether the filament reaches the toolhead sensor before or after you choose.
3. `PURGE_FILAMENT` runs at that temperature straight after the load. It ends by cooling the
   hotend to 150 °C and parking.
4. A second prompt offers **Purge more** or **Done**.

### With AFC

1. The buttons come from AFC's `default_material_temps`. The choice is written to the toolhead's
   lane with `SET_MATERIAL` and `AFC_SET_SPOOL_TEMP`, so AFC's own auto-load heats to it. This
   works while the lane is empty, which the AFC panel does not allow for a standalone toolhead
   lane.
2. AFC loads the filament. AFC reports the lane as `Tooled` when its push to the nozzle starts,
   not when it ends, so the flow waits for the computed duration of that push plus
   `variable_settle` seconds, then for the extruder stepper to be disabled again and for the
   `tool_end` sensor (if there is one) to see the filament. If `tool_end` stays clear for 10
   more seconds, the swap ends with an error instead of offering a purge. G-code extrusion
   during the push would collide with it. The choice is then written to the lane again, because
   AFC resets a lane's material when it loads.
3. A prompt offers a purge at that temperature, for example "Purge ABS at 260 °C?". **Purge**
   runs `PURGE_FILAMENT` and offers **Purge more**; **Done** ends the swap.

If AFC finishes loading before you choose, the material prompt stays up and the purge prompt
follows your choice. **Skip** declines the material only: the purge is still offered after the
load, at the temperature AFC resolves for the lane (its `default` entry if the lane has no
material).

## Unloading

Without AFC, the material chosen in the swap is remembered, and `UNLOAD_FILAMENT` uses it. Pressing
Unload with the hotend set lower than that material needs opens a prompt instead of unloading:

- **Unload at 260°C** — reheat to the remembered material's temperature, then unload.
- **Keep 175°C** — unload at the current target, but never below `min_extrude_temp + 5`.
- **Change material** — the material prompt, with **Custom temp**; the choice replaces the
  remembered one.
- **Cancel** — do nothing.

No prompt appears, and the unload starts at once, when the target is already at or above the
remembered temperature, when nothing is remembered but a target above `min_extrude_temp + 5` is
set, during a paused print, or when `TEMP=<n>` is given. With nothing remembered and no usable
target, the material prompt opens directly.

The material is remembered until Klipper restarts or the filament is gone, so a failed unload can
be repeated. "Gone" means one of:

- a new swap starts (filament enters the upstream sensor),
- filament arrives at a toolhead sensor that calls `_AUTO_LOAD_FILAMENT` while no swap is waiting
  for it, or
- the sensor named in `_CLIENT_VARIABLE.runout_sensor` reads empty when Unload is pressed.

All three are optional; without any sensor the material is only replaced by a new choice.

Every purge uses the new material's temperature. When going from a hot material to one that must
not see that temperature (ABS to TPU, say), run a cleaning filament through first and declare it
as the hot material.

## Configuration

```ini
[include nerdygriffin-macros/filament_swap.cfg]
```

Without this include, `_FILAMENT_INSERT_PREPARE` only homes, parks and preheats a cold printer.

Override the material buttons, the custom temperature grid or the timeouts in your overrides file:

```ini
[gcode_macro _FILAMENT_SWAP_VARS]
variable_materials: {'PLA': 220, 'PETG': 255, 'ABS': 260, 'ASA': 260, 'TPU': 230}
variable_custom_temps: [190, 200, 210, 220, 230, 240, 250, 260, 270, 280, 290, 300]
variable_timeout: 600  # Seconds to wait for the material choice and the load
variable_prompt_timeout: 1800 # Seconds before an unanswered prompt closes and the swap ends; 0 = never
variable_settle: 1     # Seconds added to the computed duration of AFC's load push
```

`variable_materials` is only used without AFC. With AFC, add materials to
`default_material_temps` in `AFC.cfg`.

## Limitations

- Prompt buttons are G-code, so they wait for a running macro. A choice made while the printer is
  still homing takes effect when the homing finishes.
- Closing a prompt with its window button does not end the swap; it simply times out. Use **Skip**
  or **Done**.
- A prompt left unanswered for `prompt_timeout` seconds (30 minutes) closes and the swap ends. The
  countdown restarts each time a prompt is shown. The hotend is left as it is; `[idle_timeout]`
  turns it off.
- With AFC, the swap waits for `Tooled` for `timeout` seconds after the insert, then closes the
  prompt and gives up.

## Macros

- `_FILAMENT_SWAP_VARS` — Settings and state
- `_FILAMENT_SWAP_START` — Called by `_FILAMENT_INSERT_PREPARE`; shows the material prompt and,
  with AFC, starts watching the lane
- `_FILAMENT_SWAP_PROMPT` / `_FILAMENT_SWAP_PROMPT_TEMP` — Material and temperature prompts
- `_FILAMENT_SWAP_SELECT [MATERIAL=<name>] TEMP=<n>` — Applies the choice; without AFC also loads
  filament already at the toolhead
- `_FILAMENT_SWAP_SKIP` — Declines the material prompt
- `_FILAMENT_SWAP_AFC_APPLY` — Writes the choice to the AFC lane
- `_FILAMENT_SWAP_WATCH` (delayed G-code) — Polls the AFC lane until it is `Tooled`
- `_FILAMENT_SWAP_LOADED` — Called by `_AUTO_LOAD_FILAMENT` after the feed; starts the purge
- `_FILAMENT_SWAP_PROMPT_PURGE` / `_FILAMENT_SWAP_PURGE TEMP=<n>` — Purge prompt and purge
- `_FILAMENT_SWAP_END` — Closes the prompt and ends the swap
- `_FILAMENT_SWAP_FORGET` — Clears the remembered material
- `_FILAMENT_UNLOAD_PROMPT` — Called by `UNLOAD_FILAMENT`; unloads at once or asks first
- `_FILAMENT_UNLOAD_SELECT TEMP=<n>` — Closes the unload prompt and runs `UNLOAD_FILAMENT TEMP=<n>`
- `_FILAMENT_SWAP_PROMPT_ARM` — Restarts the prompt countdown; called after every prompt
- `_FILAMENT_SWAP_PROMPT_TIMEOUT` (delayed G-code) / `_FILAMENT_SWAP_EXPIRE` — End the swap when
  the countdown runs out

## Dependencies

- `filament_management.cfg` — `PURGE_FILAMENT`, `UNLOAD_FILAMENT`, `_AUTO_LOAD_FILAMENT`,
  `_FILAMENT_INSERT_CATCH_UP`
- `gcode_features.cfg` — `[respond]`
- `beeper.cfg` — `M300`
- Optional: AFC
