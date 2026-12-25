# Macros from older configurations

This comparison records which definitions from the older configurations were omitted or replaced in the active AKS Voron 2.4 R2 configuration. See [Macros.md](Macros.md) for the commands included by the current `printer.cfg`.

## AKSConfig and Siboor 350 mm Cartographer

All eight public macro names are still available: `G32`, `PRINT_START`, `PRINT_END`, `PAUSE`, `RESUME`, `CANCEL_PRINT`, `LOAD_FILAMENT`, and `UNLOAD_FILAMENT`.

The internal `_TOOLHEAD_PARK_PAUSE_CANCEL` helper was replaced by parking logic in `PAUSE`. The old pause retract and resume unretract, end-of-print parking, cancel parking, and display messages were left out. The automatic prime line is included in `PRINT_START`.

## GeminiAI

| Older file or area | Macro names left out |
| --- | --- |
| `specialmacros.cfg` | `TEST_SPEED` |
| `marcosHighend.cfg` | `OFF`, `PID_TUNE_ALL`, `EXCITATE_AXIS_SHAPER` |
| Homing and parking | `CG28`, `PARK_CENTER`, `PARK_FRONT`, `PARK_REAR` |
| Nozzle and heating | `NOZZLE_WIPE`, `LINE_PURGE`, `HEAT_SOAK` |
| Automatic LED status | `STATUS_HEATING`, `STATUS_PRINTING`, `STATUS_READY` |
| Internal helpers | `_HOME_X`, `_HOME_Y`, `_USER_VARIABLES` |

`PRINT_START` draws the AKSConfig-style prime line. Automatic nozzle wiping still needs measured brush coordinates. The printer uses physical X and Y switches, so the old sensorless homing override was excluded. The active `G32` covers the gantry leveling workflow from `marcosHighend.cfg`.

## PrinterConfigs

| Area | Public macro definitions left out |
| --- | --- |
| Print and filament aliases | `START_PRINT`, `END_PRINT`, `CHANGE_FILAMENT`, `M125`, `M701`, `M702`, `M900` |
| Parking, cleaning, and purge | `PARK`, `CLEAN_NOZZLE`, `PRIMELINE`, `PURGE` |
| Heat soak and adaptive mesh | `HEATSOAK_CHAMBER`, `ADAPTIVE_BED_MESH`, `COMPUTE_MESH_PARAMETERS` |
| Calibration and diagnostics | `CALIBRATE`, `CALIBRATE_Z`, `FLOW_MULTIPLIER_CALIBRATION`, `COMPUTE_FLOW_MULTIPLIER`, `PRESSURE_ADVANCE_CALIBRATION`, `TEST_RESONANCES`, `TEST_SPEED` |
| Probe and leveling wrappers | `ACTIVATE_PROBE`, `DEACTIVATE_PROBE`, `PROBE_ACCURACY`, `PROBE_CALIBRATE`, `BED_MESH_CALIBRATE`, `QUAD_GANTRY_LEVEL`, `Z_TILT_ADJUST` |
| Lights, spool tracking, and shutdown | `LIGHT_ON`, `LIGHT_OFF`, `STATUS_LEDS`, `SET_LOGO_LEDS_OFF`, `SET_NOZZLE_LEDS_OFF`, `SET_NOZZLE_LEDS_ON`, `SET_ACTIVE_SPOOL`, `CLEAR_ACTIVE_SPOOL`, `SHUTDOWN` |
| G-code wrappers | `G00`, `G01`, `G02`, `G03`, `G04`, `M109`, `M190`, `M204`, `M205` |

The active config uses the Klipper or Cartographer implementations of commands such as `BED_MESH_CALIBRATE` and `QUAD_GANTRY_LEVEL`. The older Klippain startup, MMU, probe docking, servo, fan tachometer, LED, and calibration helpers were also left out.

The active config now includes its own `PARK_FRONT` and `HEATSOAK_BED` implementations.
