# AKS Voron 2.4 R2 configuration setup

These Klipper files are a custom 350 mm starting configuration. They are **not ready to operate the printer** until the machine specific values below are verified. Only copy the contents of this folder to the printer's Klipper config directory after checking the actual wiring.

## Confirmed by the owner

- 350 mm Voron 2.4 R2; Octopus V1 is the only mainboard; BTT SB2240 is the toolhead board.
- Cartographer on CAN with touch Z homing; physical X and Y endstop switches.
- LDO-42STH48-2504AH A/B motors with TMC2240 drivers; Bholonath Z motors.
- Phaetus Dragon normal flow hotend with PT1000 sensor.
- CW2 extruder with novo3D 36 mm round NEMA 14 motor, SKU G4 004, and integrated 10 tooth gear.
- X Omron D2F-01L and Y Omron SS-5GL physical endstop switches.
- Owner confirmed the X endstop is connected to SB2240, the Y endstop to Octopus, and Nevermore, both controller fans, exhaust, and Pi cooling fan are installed.
- Raspberry Pi 3 is the host computer.
- 350 × 350 mm bed with an intentional 300 × 300 mm, 220 V AC / 600 W silicone heater pad. Its built in thermistor type is not stated by the product listing.
- Owner confirmed the installed bed sensor is ATC Semitec 104GT-2 on the Octopus PF3 input, as in AKSConfig.
- Silicone nozzle brush, Type 1; installed brush position is still needed for a cleaning macro.
- 340 mm Z software limit, matching Siboor's 350 mm Voron 2.4 configuration as selected by the owner.
- Stealthburner RGBW LED set; Siboor's 350 mm file uses three GRBW LEDs.

## Files

- `printer.cfg`: MCUs, printer limits, includes.
- `motion.cfg`: X/Y/Z motors, drivers, and physical X/Y endstops.
- `toolhead.cfg`: SB2240 extruder, PT1000, fans, and LEDs.
- `cartographer.cfg`: scanner, safe Z homing, mesh.
- `bed_fans.cfg`: bed heater, Nevermore, electronics fans.
- `leveling.cfg`: quad gantry leveling points.
- `macros.cfg`: basic start, end, and G32 macros.
- `pi_fan.cfg`: Raspberry Pi 3 cooling fan on owner-confirmed Octopus FAN4/PD14; included in `printer.cfg`.
- `Specifications.md`: hardware evidence and remaining questions.
- `CAN_IDs.md`: selected Octopus and SB2240 IDs; Cartographer ID pending.

## Required before Klipper can start

1. The owner confirmed that the Octopus and SB2240 CAN IDs are in AKSConfig: `319319024e88` and `7f4959a3c4f6`. They are recorded in `CAN_IDs.md` and configured in `printer.cfg`. Replace the Cartographer `REPLACE_WITH_CARTOGRAPHER_CAN_UUID` value with its generated ID from this printer. The Cartographer scanner module must be installed on the Klipper host.
2. Verify the SB2240 board revision and pin map: X switch PB6, extruder step/dir/enable PD0/PD1/PD2, heater PB13, PT1000 PA3, fans PA1/PA0, and TMC2240 SPI pins. The `AKSConfig` hotend file uses EBB pin names that do not match the SB2240 V1 map in `PrinterConfigs`.
3. Verify Octopus X/Y TMC2240 chip selects PC4/PD11 and shared SPI PA5/PA7/PA6. The LDO-42STH48-2504AH motor rating is 2.5 A/phase, which is not a command to set Klipper run current to 2.5 A. Tune the draft 0.8 A setting for the drivers, cooling, and machine. Confirm the installed Z drivers are TMC2209 and the Bholonath motor current limit before changing 0.8 A.
4. The owner confirmed the bed sensor is `ATC Semitec 104GT-2`; check that it reads ambient temperature correctly before heating. Siboor's 350 mm Cartographer config and AKSConfig both assign Octopus PA3 (HE1) to the bed SSR control and PF3 (TB) to the bed sensor; verify the actual wires. An older note lists PA1 for the bed. Check SSR rating, mains wiring, grounding, and fuse.
5. The owner confirmed the Omron D2F-01L X switch is plugged into SB2240 X STOP / STOP1. The SB2240 V1 map assigns this to PB6, matching the draft. The Omron SS-5GL Y switch connects to Octopus and is mapped to PG9 from AKSConfig/Siboor. Check polarity with `QUERY_ENDSTOPS`, then test each motor direction with small moves and confirm Z motor order before quad gantry leveling.
6. Measure the Cartographer X/Y offset and complete its touch and scanner calibration. `x_offset: 0` and `y_offset: 21` are copied from AKSConfig and need measurement. Verify the probe reaches all bed mesh and quad gantry points. The Z software limit is 340 mm, matching Siboor's 350 mm config; check clearance before approaching it.
7. Confirm the CW2 motor's current rating from its marking or a reliable datasheet. The seller page says both 0.5 A and 1 A in different sections; the draft uses a provisional 0.45 A TMC2240 run current. Confirm gear fit, nozzle size, hotend fan operation, LED type/count, and fan voltage selectors. Nevermore is FAN0/PA8 and exhaust is FAN3/PD13 according to the owner's diagram. `PRINT_START` sets exhaust speed by `MATERIAL` and `PRINT_END` turns it off. Run heater PID calibration and extruder rotation distance calibration only after sensor readings are plausible.
8. The owner confirmed the installed 24 V Raspberry Pi cooling fan is plugged into **FAN4** on the Octopus V1, mapped to **PD14**. FAN4 is next to exhaust FAN3 in the numbered outputs. Set FAN4's voltage selector to 24 V and check polarity with power disconnected. `[include pi_fan.cfg]` is enabled in `printer.cfg` for host temperature control. The attached Siboor wiring diagram labels its mainboard **Octopus Pro (446)**, so use the labels printed on the actual Octopus V1 when locating FAN4.

## Exhaust material profiles

The slicer's start G-code must pass the material name as `MATERIAL` to `PRINT_START`, for example `PRINT_START BED=60 EXTRUDER=210 MATERIAL=PLA`. Profile speeds in `macros.cfg` are starting values, not a universal standard: PLA 100%, PETG 60%, TPU/TPE 50%, ABS/ASA/PC/PA/NYLON 10%, and unrecognized materials 30%. Check that the exhaust fan actually spins at 10%; raise the low speed if it stalls. For enclosed materials, adjust exhaust and filtration to your chamber temperature and ventilation setup. `PRINT_END` turns the exhaust off. Manual `SET_FAN_SPEED FAN=exhaust SPEED=...` remains available.

`G32` switches off the nozzle heater and waits for the nozzle to be at or below 140 °C before Cartographer touch homing. `PRINT_START` heats the nozzle to print temperature only after gantry leveling and bed mesh. Remove any filament ooze from the nozzle before touch probing. The installed brush's coordinates are not yet known, so no automatic wipe movement has been added.

## Source choices

`AKSConfig` and Siboor's `[Cartographer]350 Model VORON 2.4 AUG.cfg` agree on Octopus PA3/PF3 bed pins, X/Y motor pins and TMC2240 SPI pins, and Z motor pins. `PrinterConfigs` supplied the SB2240 V1 pin map because Siboor's EBB `gpio` pin names do not describe this board. `GeminiAI` supplied the PT1000 direct input option. The old BTT Eddy configuration and sensorless homing sections are excluded because the owner confirmed Cartographer and physical switches.
