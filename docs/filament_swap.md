# Filament Swap (filament_swap.cfg)

The `filament_swap.cfg` file assists a manual filament change on an idle printer. It starts when
filament enters an upstream sensor, and uses `action:prompt` dialogs, so it works from
KlipperScreen, Mainsail and Fluidd.

## What happens

1. Filament enters the upstream sensor (the BTT SFS switch in
   [filament_sensors.cfg](filament_sensors.md)). `_FILAMENT_INSERT_PREPARE` homes if needed, moves
   to the purge position and, if the hotend is off, sets it to `min_extrude_temp + 5` without
   waiting. Nothing happens during a print or pause, or if the toolhead sensor already sees
   filament.
2. The material is chosen, the filament is loaded and the old material is purged. How depends on
   whether AFC is installed.

### Without AFC

1. A prompt asks which material was inserted. Each button sets that material's temperature;
   **Custom temp** offers a grid of temperatures instead. **Skip** ends the swap and leaves the
   printer as it is.
2. `_AUTO_LOAD_FILAMENT` waits for the chosen temperature and feeds the filament to the nozzle. It
   does not matter whether the filament reaches the toolhead sensor before or after you choose.
3. `PURGE_FILAMENT` runs at that temperature straight after the load. It ends by cooling the
   hotend to 150 °C and parking.
4. A second prompt offers **Purge more** or **Done**.

### With AFC

1. There is no material prompt. Set the lane's material in the AFC panel as usual; AFC's own
   auto-load heats to that material's temperature and loads.
2. When the lane reports `Tooled`, a prompt offers a purge at the lane's temperature, for example
   "Purge ABS at 260 °C?". The temperature is the lane's `extruder_temp` if set, otherwise its
   material looked up in AFC's `default_material_temps`, otherwise AFC's `default` entry.
3. **Purge** runs `PURGE_FILAMENT` at that temperature and offers **Purge more**; **Done** ends
   the swap.

The purge is a button here rather than automatic because the lane may still carry the previous
spool's material. If the prompt shows the wrong one, press **Done**, correct the lane, and run
`PURGE_FILAMENT` yourself.

Every purge uses the new material's temperature. When going from a hot material to one that must
not see that temperature (ABS to TPU, say), run a cleaning filament through first and declare it
as the hot material.

## Configuration

```ini
[include nerdygriffin-macros/filament_swap.cfg]
```

Without this include, `_FILAMENT_INSERT_PREPARE` only homes, parks and preheats a cold printer.

Override the material buttons, the custom temperature grid or the timeout in your overrides file:

```ini
[gcode_macro _FILAMENT_SWAP_VARS]
variable_materials: {'PLA': 220, 'PETG': 255, 'ABS': 260, 'ASA': 260, 'TPU': 220}
variable_custom_temps: [190, 200, 210, 220, 230, 240, 250, 260, 270, 280, 290, 300]
variable_timeout: 600  # Seconds to wait for the material choice and the load
```

`variable_materials` is only used without AFC. With AFC, add materials to
`default_material_temps` in `AFC.cfg`.

## Limitations

- Prompt buttons are G-code, so they wait for a running macro. A choice made while the printer is
  still homing takes effect when the homing finishes.
- Closing a prompt with its window button does not end the swap; it simply times out. Use **Skip**
  or **Done**.
- With AFC, the swap waits for `Tooled` for `timeout` seconds after the insert and then gives up
  silently.

## Macros

- `_FILAMENT_SWAP_VARS` — Settings and state
- `_FILAMENT_SWAP_START` — Called by `_FILAMENT_INSERT_PREPARE`; shows the material prompt, or
  with AFC starts watching the lane
- `_FILAMENT_SWAP_PROMPT` / `_FILAMENT_SWAP_PROMPT_TEMP` — Material and temperature prompts
- `_FILAMENT_SWAP_SELECT TEMP=<n>` — Applies the choice; loads filament already at the toolhead
- `_FILAMENT_SWAP_WATCH` (delayed G-code) — Polls the AFC lane until it is `Tooled`
- `_FILAMENT_SWAP_LOADED` — Called by `_AUTO_LOAD_FILAMENT` after the feed; starts the purge
- `_FILAMENT_SWAP_PROMPT_PURGE` / `_FILAMENT_SWAP_PURGE TEMP=<n>` — Purge prompt and purge
- `_FILAMENT_SWAP_END` — Closes the prompt and ends the swap

## Dependencies

- `filament_management.cfg` — `PURGE_FILAMENT`, `_AUTO_LOAD_FILAMENT`, `_FILAMENT_INSERT_CATCH_UP`
- `gcode_features.cfg` — `[respond]`
- `beeper.cfg` — `M300`
- Optional: AFC
