# Filament Management (filament_management.cfg)

The filament management macros provide hardware-agnostic loading, unloading, and purging operations with automatic AFC (Automated Filament Control) detection and safe parking.

## Usage

```gcode
LOAD_FILAMENT           # Load filament into hotend
UNLOAD_FILAMENT         # Unload filament from hotend
UNLOAD_FILAMENT TEMP=260 # Unload at this temperature, without asking
PURGE_FILAMENT          # Purge a small amount of filament
```

> **Note**:
>
> Temperature is automatically determined from `printer.extruder.target`. Set target temperature via your frontend (Mainsail/Fluidd) or KlipperScreen before calling these macros.
>
> `UNLOAD_FILAMENT` also takes `TEMP=<n>`. Without it, and with [filament_swap.cfg](filament_swap.md)
> included on a printer without AFC, it asks for the temperature when the hotend is set lower than
> the loaded material needs. It restores the part cooling fan to its previous speed when it is done.

## Configuration

### Filament distances

Override in your `printer.cfg` to match your hotend:

```ini
[gcode_macro LOAD_FILAMENT]
variable_load_distance: 60      # Adjust for your hotend (default: 50mm)
variable_purge_distance: 50     # Increase purge amount (default: 25mm)

[gcode_macro UNLOAD_FILAMENT]
variable_unload_distance: 96.8  # Adjust for your hotend (default: 50mm)
```

### Filament motion sensor

The shared macros disable the filament motion (encoder) sensor during filament operations,
pauses and idle time, and enable it once a print is running. The sensor is looked up by name
and every call goes through `_SET_MOTION_SENSOR`, which does nothing if the sensor is not
configured. The default is `""` (no sensor), so set the full object name in your `printer.cfg`
to enable it:

```ini
[gcode_macro _FILAMENT_SENSOR_VARS]
variable_motion_sensor: "filament_motion_sensor encoder_sensor"  # default: "" (all sensor calls skipped)
```

For a BTT SFS V2.0, [filament_sensors.cfg](filament_sensors.md) defines `encoder_sensor` and its
switch companion; you only set the pins.

### Auto-load on insert

`_AUTO_LOAD_FILAMENT` is a minimal stand-in for AFC's auto-load on printers without a
multi-material unit. Call it from the `insert_gcode` of a toolhead filament sensor:

```ini
[filament_switch_sensor extruder_tool_start]
switch_pin: ^nhk:gpio3
insert_gcode:
    _AUTO_LOAD_FILAMENT
```

When the extruder is at or above `min_extrude_temp` it feeds `load_distance` at
`load_speed` with the toolhead acceleration temporarily capped to `load_accel`, then
confirms against `end_sensor` if that sensor exists. The defaults match AFC's standalone
auto-load. When the extruder is cold it only posts a message, unless a
[filament swap](filament_swap.md) is in progress: then it waits for the chosen temperature,
feeds, and starts the purge. It does nothing while a print is running, or when AFC is installed. Klipper itself only fires `insert_gcode`
while the printer is idle or paused.

```ini
[gcode_macro _AUTO_LOAD_FILAMENT]
variable_load_distance: 72      # Toolhead sensor to nozzle tip (default: 72mm)
variable_load_speed: 25         # mm/s (default: 25)
variable_load_accel: 5          # mm/s^2 (default: 5)
variable_end_sensor: "filament_switch_sensor extruder_tool_end"  # "" to skip confirmation
```

### Prepare on insert

`_FILAMENT_INSERT_PREPARE` gets the toolhead ready while you are still feeding filament towards
it. Call it from the `insert_gcode` of a sensor upstream of the toolhead
([filament_sensors.cfg](filament_sensors.md) already does):

```ini
[filament_switch_sensor switch_sensor]
insert_gcode:
    _FILAMENT_INSERT_PREPARE
```

With [filament_swap.cfg](filament_swap.md) included, it acts whenever no print is running or
paused and the toolhead sensor (`_CLIENT_VARIABLE.runout_sensor`) sees no filament. It homes if
needed (a printer with its motors off runs a full `G28`), moves to the purge position, sets the
hotend to `min_extrude_temp + 5` if it is off, and hands over to the swap flow without waiting
for the temperature.

Without `filament_swap.cfg` it acts only when the hotend is also off and below
`min_extrude_temp`, waits for the temperature, and leaves the hotend there until you change it
or the idle timeout turns it off.

Klipper suppresses `insert_gcode` while other G-code is running, so filament that reaches the
toolhead sensor during the homing or a heat-up wait would not trigger `_AUTO_LOAD_FILAMENT` on
its own. `_FILAMENT_INSERT_CATCH_UP` covers this: it checks the sensor named in
`_CLIENT_VARIABLE.runout_sensor` and runs the auto-load itself if filament is already there. It
is called after the wait, or by the swap flow when the material is chosen. `_AUTO_LOAD_FILAMENT`
ignores a second trigger within 15 seconds of a load, so the two paths cannot feed twice. With
AFC installed the check is skipped; AFC's own auto-load is unaffected.

### Parking positions

Park position priority (highest to lowest):

1. `_TOOLHEAD_PARK_VARS` explicit coordinates (if both X and Y are set)
2. `_CLIENT_VARIABLE.use_custom_pos` (Mainsail's park position setting)
3. AFC brush location (if `_AFC_BRUSH_VARS` is defined)
4. Auto-calculated: center X / front Y for load; X=10 / front Y for purge

To set explicit park positions:

```ini
[gcode_macro _TOOLHEAD_PARK_VARS]
variable_custom_load_x: 60.0    # X for load/unload (None = auto: bed center)
variable_custom_load_y: 10.0    # Y for load/unload (None = auto: front + 10mm)
variable_custom_purge_x: 10.0   # X for purge (None = auto: 10mm)
variable_custom_purge_y: 10.0   # Y for purge (None = auto: front + 10mm)
```

Set any coordinate to `None` to fall through to the next priority level.
Z height is automatically calculated as 75% of max Z, rounded down to the nearest 10mm.

> **Note**:
>
> Only override variables that differ from defaults. See the macro definitions in `filament_management.cfg` for all available options and default values.

## Internal Macros

These macros are called automatically and should not be invoked directly:

### Operation lifecycle

- `_FILAMENT_OPERATION_INIT` — Common initialization: saves gcode state, disables the motion sensor, determines extruder temperature (with idle-timeout restore), homes if needed, and starts heating
- `_FILAMENT_OPERATION_CLEANUP` — Common cleanup: parks toolhead, re-enables the motion sensor (if it was enabled), restores gcode state, and emits a completion beep
- `_HEAT_AND_PARK` — Parks the toolhead then waits for extruder temperature (`_FILAMENT_HEAT_WAIT`)
- `_FILAMENT_HEAT_WAIT TEMP=<n>` — Sets the hotend and waits until it is within 1 °C below the
  target or hotter. Unlike `M109`, it does not wait for an overshoot to settle
- `_SET_MOTION_SENSOR ENABLE=0|1` — Toggles the sensor named in `_FILAMENT_SENSOR_VARS`; silently does nothing if the name is empty or the sensor does not exist. Other files call it guarded on `is defined`, so they work without this file

### Parking helpers

- `_TOOLHEAD_PARK_LOAD_UNLOAD MODE=load|purge` — Resolves park position via the priority chain above and moves there. Z park is skipped when paused or printing.
- `_TOOLHEAD_PARK_PURGE` — Thin wrapper: calls `_TOOLHEAD_PARK_LOAD_UNLOAD MODE=purge`

### Retraction helpers

- `_CONDITIONAL_RETRACT` / `_CONDITIONAL_UNRETRACT` live in [revo.cfg](revo.md); the load, unload and purge macros only update their `needs_unretract` state when that file is included

### Auto-load helpers

- `_AUTO_LOAD_FILAMENT` — Feeds inserted filament to the nozzle when the extruder is hot, or starts the [filament swap](filament_swap.md) prompt when it is cold and no print is paused; intended for a toolhead sensor's `insert_gcode`
- `_AUTO_LOAD_FILAMENT_CHECK` — Reads the end sensor after the feed finishes and reports success or failure
- `_AUTO_LOAD_FILAMENT_FEED` — The feed move itself, so it can follow a temperature wait
- `_AUTO_LOAD_FILAMENT_MARK` — Restarts the 15-second debounce window
- `_FILAMENT_INSERT_PREPARE` — Homes, parks at the purge position and preheats when no print is active; intended for an upstream sensor's `insert_gcode`
- `_FILAMENT_INSERT_CATCH_UP` — Runs `_AUTO_LOAD_FILAMENT` if filament is already at the toolhead sensor

### Delayed G-code Macros

- `ENABLE_ENCODER_SENSOR` — Enables the motion sensor via `_SET_MOTION_SENSOR`
- `DISABLE_ENCODER_SENSOR` — Disables the motion sensor via `_SET_MOTION_SENSOR` (runs 1 second after startup to prevent false triggers)

> **Note**:
>
> `ENABLE_ENCODER_SENSOR` and `DISABLE_ENCODER_SENSOR` are automatically called by `client.cfg` and `print_macros.cfg` at appropriate times. You typically don't need to call them directly unless implementing custom print workflows.
