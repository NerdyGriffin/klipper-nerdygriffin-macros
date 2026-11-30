# TODO - klipper-nerdygriffin-macros

## Backlog

### STATUS_MACROS LED Parametrization

- [ ] **Color palettes**: Add `variable_color_*` dicts (e.g., `ready_color`, `heating_color`) for per-printer color tuning
  - Add inline dict examples for color palettes in `status_macros.md` documentation
  - Pattern:

```text
variable_colors: {
        'logo': { # Colors for logo states
            'busy': {'r': 1.0, 'g': 1.0, 'b': 0.0, 'w': 0.0},
            'calibrating_z': {'r': 0.8, 'g': 0.0, 'b': 0.35, 'w': 0.0},
            'cleaning': {'r': 0.0, 'g': 0.02, 'b': 0.5, 'w': 0.0},
            'heating': {'r': 0.3, 'g': 0.18, 'b': 0.0, 'w': 0.0},
            'homing': {'r': 0.0, 'g': 0.6, 'b': 0.2, 'w': 0.0},
            'leveling': {'r': 0.5, 'g': 0.1, 'b': 0.4, 'w': 0.0},
            'meshing': {'r': 0.2, 'g': 1.0, 'b': 0.0, 'w': 0.0},
            'off': {'r': 0.0, 'g': 0.0, 'b': 0.0, 'w': 0.0},
            'party': {'r': 0.0, 'g': 1.0, 'b': 1.0, 'w': 1.0},
            'printing': {'r': 0.0, 'g': 0.0, 'b': 1.0, 'w': 0.0},
            'ready': {'r': 0.01, 'g': 0.01, 'b': 0.01, 'w': 0.1},
        },
        'nozzle': { # Colors for nozzle states
            'heating': {'r': 0.8, 'g': 0.35, 'b': 0.0, 'w': 1.0},
            'off': {'r': 0.0, 'g': 0.0, 'b': 0.0, 'w': 0.0},
            'on': {'r': 0.0, 'g': 0.0, 'b': 0.0, 'w': 1.0},
            'party': {'r': 1.0, 'g': 1.0, 'b': 1.0, 'w': 1.0},
        },
        'chamber': { # Colors for chamber states
            'busy': {'r': 1.0, 'g': 1.0, 'b': 0.0, 'w': 0.0},
            'calibrating_z': {'r': 0.8, 'g': 0.0, 'b': 0.35, 'w': 0.0},
            'cleaning': {'r': 0.0, 'g': 0.02, 'b': 0.5, 'w': 0.0},
            'heating': {'r': 0.3, 'g': 0.18, 'b': 0.0, 'w': 0.0},
            'homing': {'r': 0.0, 'g': 0.6, 'b': 0.2, 'w': 0.0},
            'leveling': {'r': 0.5, 'g': 0.1, 'b': 0.4, 'w': 0.0},
            'meshing': {'r': 0.2, 'g': 1.0, 'b': 0.0, 'w': 0.0},
            'off': {'r': 0.0, 'g': 0.0, 'b': 0.0, 'w': 0.0},
            'on': {'r': 1.0, 'g': 1.0, 'b': 0.5, 'w': 1.0},
            'party': {'r': 0.0, 'g': 1.0, 'b': 1.0, 'w': 1.0},
            'ready': {'r': 0.01, 'g': 0.01, 'b': 0.01, 'w': 0.1},
        },
    }
```

- [ ] <https://github.com/SanaaHamel/nevermore-controller> has a `fan_policy` that could be used as a model for a Nevermore `vent_policy`.
  - We could fork the firmware repo and port the vent policy to the firmware, so that the Nevermore vent is controlled by the intake sensor and a `vent_policy_control:` with options for `pid` or `watermark` control, just like Klipper `[heater]` and `[temperature_fan]` objects.
  - `voc_vent_max` becomes `vent_policy_voc_passive_max: 250` (like the existing `fan_policy_voc_passive_max`)

## Next

### Code Quality

- [ ] **Consistent status display/message patterns** (post LED standardization)
- [ ] **Look for additional opportunities to reduce duplicate code** by using abstractions or helper macros

### Nevermore Vent

- [ ] **Mirror Klipper-native heater variables in `_NEVERMORE_VARS`** (`control`, `pid_Kp` / `pid_Ki` / `pid_Kd`, `max_delta`, `smooth_time`), so the vent is tuned with the same vocabulary as a Klipper heater
  - [x] `margin` → `temp_max_delta`, `voc_margin` → `voc_max_delta` (Klipper `max_delta`; `fb4fd36`)
  - [ ] `control: 'pid'` / `'watermark'`, replacing the `kp: 0` sentinel
  - [ ] `kp` → `pid_kp` (macro variable names are lowercase)
  - [ ] `pid_ki`, `pid_kd`, defaulting to 0 so behaviour stays proportional-only
    - Both need state carried between polls (integral with anti-windup, previous temperature) and use `poll_interval` as the time step — implement fully, or only reserve the names?
  - [ ] `smooth_time` for the temperature fed to the policy
    - Klipper's 1 s default smooths nothing against a 30 s poll — scale the default with `poll_interval`, or smooth as an EMA across polls?
  - [ ] Rename any per-printer overrides of the old names in both printer configs; update `nevermore.md` and the header comment
  - Document the sign: Klipper's error is `requested - measured` (heating); the vent cools, so it is `measured - target`
  - `voc_max_delta` is one-sided (below `voc_vent_max`), where Klipper's `max_delta` is symmetric
  - Done when default behaviour during a print and at idle is unchanged and `control: 'watermark'` reproduces today's `kp: 0` behaviour

### Upstream

- [ ] **Nevermore vent policy in firmware**: Propose an intake-sensor-driven vent servo policy (temperature + VOC, like the existing `fan_policy`) to [nevermore-controller](https://github.com/SanaaHamel/nevermore-controller)
  - The chamber target would need a new characteristic/config command; until then `nevermore.cfg` keeps the policy in a `delayed_gcode`
  - Refactor `nevermore-klipperscreen-addon` to use the new policy once implemented in a fork of `nevermore-controller`.
- [ ] **Nevermore panel in Mainsail** (after the vent policy is in firmware): Propose a dedicated dashboard panel to [mainsail-crew/mainsail](https://github.com/mainsail-crew/mainsail), shown when `printer.nevermore` exists
  - Mainsail has no plugin system; the AFC, Happy Hare and LED-effects panels are all Mainsail source (`src/components/panels/AfcPanel.vue`, #2231), each keyed on a Klipper object's `get_status()`
  - Needs vent position and policy state in `nevermore`'s `get_status()` — upstream will not read `_NEVERMORE_VARS`
  - PRs from authors not in `.github/VOUCHED.td` are auto-closed: open an issue or ask on Discord first
  - Fallback without Mainsail changes: a dummy `[output_pin nevermore_vent]` slider plus a `nevermore_vent_auto` toggle in Miscellaneous, routed through a `SET_PIN` wrapper (maintainers' suggestion in #484)

### Infrastructure

- [ ] **Setup automatic Prettier formatting** for Markdown files to maintain consistent style in documentation
  - [ ] GitHub Actions workflow to run linting/formatting on push to remote and pull requests
- [ ] **Monitor and optimize Klipper startup time** with plugin includes
  - Measure baseline startup time on both printers
  - Profile config parsing overhead from symlinked macros
  - Consider lazy-loading patterns for optional features if needed

---

## Completed

### Documentation Review & Updates

- [x] **rename_existing.cfg & rename_existing.md**: Review and update documentation to match actual command overrides (M18, M84, etc.)
- [x] **homing.cfg documentation**: Create user documentation for sensorless homing helpers and conditional homing utilities
- [x] **gcode_features.cfg documentation**: Create user documentation for optional G-code feature enablement
- [x] **status_macros variable updates**: Verify and document current `variable_leds` dict structure (vs legacy maps)
- [x] **README macro list**: Add undocumented macros (homing.cfg, gcode_features.cfg) to included macros section and documentation table
- [x] **Revisit Dependencies section in README**: Added Required/Optional/Provided labels for clarity

### Code Quality & Refactoring

- [x] **Chamber sensor helper**: Resolved by removing the duplication instead of extracting a helper — `notify_bed_cooled` reads `_CLIENT_VARIABLE.chamber_sensor` (full object key, default `"temperature_sensor chamber"`) directly; `HEAT_SOAK` keeps the Nevermore path and falls back to the same variable
- [x] **Nozzle wiper AFC delegation**: `NW_WIPE` sweeps via `AFC_BRUSH` / `_AFC_BRUSH_VARS` when defined, else `_NW_NOZZLE_MOVE` / `_NW_BRUSH_VARS` (now AFC-shaped); exit and park moves are derived from brush geometry and `park_loc`
- [x] **Parking velocity**: `_TOOLHEAD_PARK_LOAD_UNLOAD` reverted to `recover_velocity` (`14f80a5`)
- [x] **Guard `encoder_sensor` calls**: all `SET_FILAMENT_SENSOR SENSOR=encoder_sensor` calls now go through `_SET_MOTION_SENSOR` (name in `_FILAMENT_SENSOR_VARS`, no-op when absent); callers outside `filament_management.cfg` guard on `is defined`
- [x] **Potential shared homing helpers**: Conditional StallGuard current adjust
- [x] **`homing.cfg` partial abstraction**: Sensorless current + probe sequencing; added `variable_home_accel` to `_HOME_VARS`
- [x] **Filament management refactor**: Consolidated park macros, ternary position chains, moved `_CG28`/`M104` into `_FILAMENT_OPERATION_INIT`, eliminated `_TOOLHEAD_PARK_Z`

### Documentation Standards

- [x] **`MACRO_STYLE_GUIDE.md`**: Created `.cfg` file structure and ordering standards
- [x] **`MARKDOWN_STYLE_GUIDE.md`**: Renamed from `STYLE_GUIDE.md` to clarify scope
