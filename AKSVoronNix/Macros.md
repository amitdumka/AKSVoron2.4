# AKS Voron 2.4 R2 macros

The root [printer.cfg](printer.cfg) includes the files in [config/macros](config/macros). The macros use the existing Klipper fans, StealthBurner LEDs, and Cartographer V4 AIO setup.

See [Macros from older configurations](Dropped_Macros.md) for definitions that were omitted or replaced.

| Command | Function |
| --- | --- |
| `G32` | Clears the mesh, homes all axes, runs quad gantry leveling, scan homes Z again, and moves to bed center at Z30. Requires a calibrated Cartographer scan model. |
| `PRINT_START BED=60 EXTRUDER=210 MATERIAL=PLA` | Sets exhaust and Nevermore by material, heats and optionally soaks the bed, levels the gantry, sets Z zero by Cartographer touch, scans the mesh, heats the nozzle, and draws a front-edge prime line. Requires scan and touch calibration and a clean nozzle. |
| `HEATSOAK_BED TEMP=100 MINUTES=10` | Waits for the bed to reach its target, then holds it there for the requested time from 0 to 30 minutes. Used by `PRINT_START`. When called on its own, it leaves the bed heater at the requested target. |
| `HEATSOAK_CHAMBER TEMP=45 MINUTES=30` | Waits for a verified chamber sensor to reach the requested temperature while the bed warms the enclosure. Turns off the heaters and print fans and raises an error on timeout. |
| `PRINT_END` | Waits for queued moves to complete, turns off both heaters and the part, exhaust, and Nevermore fans, and clears the mesh. |
| `PAUSE` | Saves the print position using Klipper's pause command. With all axes homed and at least 2 mm of Z travel available, lifts up to 5 mm and parks at rear center, 10 mm inside the Y limit. The heaters keep their existing targets. |
| `RESUME` | Checks that the axes are homed and the nozzle is hot. After a park, returns over the saved XY position at clearance height before Klipper restores the print position. |
| `CANCEL_PRINT` | Cancels through Klipper, turns off both heaters and the part, exhaust, and Nevermore fans, and clears the mesh. It does not move the toolhead. |
| `M600` | Pauses for a manual filament change. Use the unload, load, and purge commands as needed, then resume. |
| `PARK_FRONT` | Lifts up to 10 mm, then parks at front center, 15 mm inside the Y minimum. Use for maintenance with all axes homed and the travel path clear. The macro requires at least 5 mm of upward clearance and rejects active virtual SD prints and paused jobs. |
| `LOAD_FILAMENT LENGTH=35` | Feeds filament already inserted into the CW2. The default is 35 mm. |
| `UNLOAD_FILAMENT LENGTH=45` | Pulls filament back through the CW2. The default is 45 mm. |
| `PURGE_FILAMENT LENGTH=10` | Extrudes a short amount from the current nozzle position. The default is 10 mm. |
| `START_FILTER SPEED=0.7` | Runs Nevermore at a fraction from 0 to 1. Omitting `SPEED` runs it at full speed. |
| `STOP_FILTER` | Stops Nevermore. |
| `TOOLHEAD_LIGHT LEVEL=0.5` | Sets all three StealthBurner LEDs to white at the given brightness. Use `LEVEL=0` to switch them off. |
| `CHECK_HOTEND_FAN` | Reports commanded hotend fan speed and measured RPM if the fan tachometer is wired and enabled. A zero reading with the fan commanded on calls for a physical check. |
| `CHECK_ADXL` | Reads the onboard SB2240 ADXL345 and reports stationary noise without toolhead motion. |
| `CALIBRATE_SHAPER AXIS=X` | Runs Klipper's resonance calibration on X. Use `AXIS=Y` for Y or omit `AXIS` to run both. Requires homed axes and an idle printer. Review the results before using `SAVE_CONFIG`. |

## Using the macros

- Have the slicer call `PRINT_START` with the first-layer bed and nozzle temperatures and the material name. Have its end G-code call `PRINT_END`. Rejecting invalid targets before starting prevents the macro from partially heating the printer due to a bad slicer argument.
- With a heated bed, ABS and ASA default to a 10-minute soak after reaching bed temperature and before homing, leveling, and mesh. Other materials default to zero. Override with `BED_SOAK=15` or skip it with `BED_SOAK=0`. Tune the soak for your enclosure and room temperature.
- After verifying the chamber sensor, pass `CHAMBER=45 CHAMBER_TIMEOUT=30` to `PRINT_START` to wait after the bed soak and before leveling. The chamber target is optional and defaults to off. Use a target your enclosure can reach with its configured exhaust speed.
- Pass `ADAPTIVE=1` to request Cartographer's native adaptive mesh with a 10 mm margin. Slicer object polygons must be registered before `PRINT_START`. If any are missing, the macro falls back to the full configured mesh. An adaptive request suppresses the fixed prime line, including on fallback. Use a slicer priming strategy inside the scanned area for adaptive jobs.
- Exact material names `ABS`, `ASA`, `PC`, `PA`, and `NYLON` enable Nevermore. Print end, cancellation, and the 30-minute Klipper idle timeout turn off heaters and the print fans. The idle timeout also releases the motors. The automatic hotend and electronics cooling use their own controls.
- With the default full mesh, the prime line follows AKSConfig. It extrudes 20 mm of filament along X125–225 at Y4 and Z0.4, then lifts to Z2. Check that this strip is clear of bed clips and the print footprint. Pass `PRIME=0` if the slicer already draws a line or the strip is occupied.
- Heat the nozzle to the filament's extrusion temperature before loading, unloading, or purging. `LENGTH` accepts values greater than 0 and up to 45 mm per call. The filament macros move only the extruder.
- If you already include Mainsail or Fluidd client macros, keep a single definition of `[pause_resume]`, `PAUSE`, `RESUME`, and `CANCEL_PRINT` across all included files. This config provides its own versions. Preserve the Pi's existing virtual SD card settings when merging.
- Check rear-center clearance before using pause parking. The nozzle brush needs measured coordinates before automatic wiping can be added.
- Run input-shaper calibration during commissioning with the travel path clear. See [Input-shaper commissioning](SETUP.md#input-shaper-commissioning).

`_PRINT_PRIME_LINE`, `_PRINT_CLEANUP`, and `_MOVE_FILAMENT` are internal helpers. The parking and filament handling patterns come from AKSConfig and PrinterConfigs. The light control follows the StealthBurner ideas in GeminiAI. [Klipper macro reference](https://www.klipper3d.org/Command_Templates.html)
