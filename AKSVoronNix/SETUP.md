# AKS Voron 2.4 R2 configuration setup

**Active profile, 30 December 2026** — `printer.cfg` now selects [Octopus-only maintenance](MAINTENANCE_MODE.md). The full old configuration is preserved in `printer-sb2240-reference.cfg` and is not enabled. Read the maintenance guide before following the historical full-printer commissioning steps below.

**Current stop point** — Read [RESUME_AT_HOME.md](RESUME_AT_HOME.md) before hardware work. The SB2240/SB0000 assembly is suspected damaged and must remain unpowered. The Pi display remains white with recurring undervoltage. Firmware and identity records below describe previously verified devices.

Keep `printer.cfg` at the root of the printer config directory and copy `config/` alongside it. Back up the active Pi configuration and saved calibration first. All three MCUs currently use CAN at 1 Mbit/s through the Octopus USB-to-CAN bridge. The verified IDs are in [CAN_IDs.md](CAN_IDs.md). The firmware updates are complete, but printing remains blocked by the extruder temperature input. Read [the resume notes](FIRMWARE_AND_RESUME.md) before commissioning.

See [Host setup](HOST_SETUP.md) for the **AKS Voron** KlipperScreen name, Moonraker baseline, and Klipper file and UI settings.

## Confirmed by the owner

- 350 mm Voron 2.4 R2; Octopus V1 is the only mainboard; BTT SB2240 is the toolhead board.
- Cartographer on CAN with touch Z homing; physical X and Y endstop switches.
- LDO-42STH48-2504AH A/B motors with TMC2209 drivers; Bholonath Z motors.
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

- `printer.cfg` holds printer limits and includes the subsystem files.
- `config/mcu/can.cfg` holds all three CAN IDs.
- `config/motion/` holds the steppers, drivers, endstops, gantry leveling, and resonance test settings.
- `config/toolhead/` holds the SB2240 extruder, PT1000, fans, and LEDs.
- `config/probe/` holds the Cartographer V4 AIO, safe Z homing, and bed mesh.
- `config/heatbed/` holds the bed heater and temperature sensor.
- `config/fans/` holds the Nevermore, electronics, exhaust, and Pi fans.
- `config/macros/` holds print, pause/resume, filament, and accessory controls. See [Macros.md](Macros.md) for commands and notes on merging with existing interface macros.
- `Specifications.md`: hardware evidence and remaining questions.
- `CAN_IDs.md`: selected Octopus and SB2240 IDs; Cartographer ID pending.

## Startup and hardware checks before printing

1. Verify the three CAN IDs in [config/mcu/can.cfg](config/mcu/can.cfg) against [CAN_IDs.md](CAN_IDs.md). All three were connected on 29 December 2026. Keep `can0` at 1 Mbit/s and use the current Cartographer plugin. Resolve the recorded extruder sensor fault before heating or motion. Firmware offsets and USB recovery identities are in [FIRMWARE_AND_RESUME.md](FIRMWARE_AND_RESUME.md).
2. Verify the SB2240 board revision and pin map: X switch PB6, extruder step/dir/enable PD0/PD1/PD2, heater PB13, PT1000 PA3, fans PA1/PA0, and TMC2240 SPI pins. The `AKSConfig` hotend file uses EBB pin names that do not match the SB2240 V1 map in `PrinterConfigs`.
3. X/Y drivers were corrected to TMC2209 after owner confirmation and successful UART reads. MOTOR0/X uses PC4 and MOTOR1/Y uses PD11. SPI is not used for these two drivers. The LDO-42STH48-2504AH motor rating is 2.5 A/phase, which is not a command to set Klipper run current to 2.5 A. Tune the draft 0.8 A setting for the drivers, cooling, and machine. Confirm the installed Z drivers are TMC2209 and the Bholonath motor current limit before changing 0.8 A.
4. The owner confirmed the bed sensor is `ATC Semitec 104GT-2`; check that it reads ambient temperature correctly before heating. Siboor's 350 mm Cartographer config and AKSConfig both assign Octopus PA3 (HE1) to the bed SSR control and PF3 (TB) to the bed sensor; verify the actual wires. An older note lists PA1 for the bed. Check SSR rating, mains wiring, grounding, and fuse.
5. The owner confirmed the Omron D2F-01L X switch is plugged into SB2240 X STOP / STOP1. The SB2240 V1 map assigns this to PB6, matching the draft. The Omron SS-5GL Y switch connects to Octopus and is mapped to PG9 from AKSConfig/Siboor. Check polarity with `QUERY_ENDSTOPS`, then test each motor direction with small moves and confirm Z motor order before quad gantry leveling.
6. Measure the Cartographer X/Y offsets. The file starts with 0 and 21 mm from AKSConfig. Complete scan calibration before using `G28 Z` or quad gantry leveling, then calibrate touch before testing the print macro. Check probe reach and clearance near the 340 mm Z limit. [Cartographer calibration](https://docs.cartographer3d.com/cartographer-probe/installation-and-setup/software-configuration/touch-calibration/)
7. Confirm the CW2 motor's current rating from its marking or a reliable datasheet. The seller page says both 0.5 A and 1 A in different sections; the draft uses a provisional 0.45 A TMC2240 run current. Confirm gear fit, nozzle size, hotend fan operation, LED type/count, and fan voltage selectors. Nevermore is FAN0/PA8 and exhaust is FAN3/PD13 according to the owner's diagram. `PRINT_START` sets exhaust speed by `MATERIAL` and `PRINT_END` turns it off. Run heater PID calibration and extruder rotation distance calibration only after sensor readings are plausible.
8. The installed 24 V Raspberry Pi cooling fan uses Octopus V1 FAN4/PD14. Check the 24 V selector and polarity with power disconnected. The host temperature fan is enabled in `printer.cfg`.

## Exhaust material profiles

The slicer's start G-code passes the material name to `PRINT_START`, for example `PRINT_START BED=60 EXTRUDER=210 MATERIAL=PLA`. The starting speeds in `config/macros/print.cfg` are PLA 100%, PETG 60%, TPU/TPE 50%, ABS/ASA/PC/PA/NYLON 10%, and other materials 30%. Check that the fan spins at 10% and raise the low speed if it stalls. `PRINT_END` turns the exhaust off. Manual control uses `SET_FAN_SPEED FAN=exhaust SPEED=...`.

`PRINT_START` starts Nevermore for ABS, ASA, PC, PA, and nylon. After the bed reaches temperature, ABS and ASA default to a 10-minute soak before gantry leveling. Set `BED_SOAK` in minutes to override it, including `BED_SOAK=0` to skip it. Print end, cancel, and the 30-minute idle timeout switch off heaters and print fans. The hotend and Pi cooling fans keep their automatic controls.

`G32` scan homes, levels the gantry, then scan homes Z again. `PRINT_START` waits for the nozzle to be at or below 140 °C, runs `CARTOGRAPHER_TOUCH_HOME`, scans the bed mesh, then heats the nozzle and draws the prime line. Clean the nozzle before touch. Automatic wiping requires the brush coordinates. [Cartographer print start sequence](https://docs.cartographer3d.com/cartographer-probe/installation-and-setup/software-configuration/print_start-template/)

## Optional sensors

| Feature | Suggested connector | Enable after checking the hardware |
| --- | --- | --- |
| Chamber thermistor | **Octopus V1 T0 / PF4**. The bed thermistor stays on TB / PF3. | With power off, connect the two leads of a passive thermistor across the two pins of T0. Match `sensor_type` to its datasheet in [config/sensors/chamber.cfg](config/sensors/chamber.cfg), enable the include in `printer.cfg`, and verify the idle reading against room temperature. The example assumes a 100K NTC with a 3950 curve. |
| Filament presence | Octopus V1 STOP3 / PG11 | Verify the selected sensor's pin order, supply, logic level and polarity. Enable [filament_runout.cfg](config/sensors/filament_runout.cfg), then use `QUERY_FILAMENT_SENSOR SENSOR=filament_runout` to check both inserted and removed states. |
| Filament motion | Octopus V1 STOP4 / PG12 | Verify the encoder wiring and output before enabling [filament_motion.cfg](config/sensors/filament_motion.cfg). Set `detection_length` from the encoder's pulse spacing and test feed versus stopped filament before relying on automatic pause. Enable only the detector inputs your sensor supplies. |
| Hotend fan tachometer | SB2240 tach input **PB15** | Verify the installed fan has a compatible tach signal and confirm the header pinout, voltage and pulses per revolution. A two-wire fan cannot report RPM. Leave the existing PA0 fan output in use if the fan still receives power there. If moving to the full four-wire header, verify its PWM and power wiring before changing the control output. Then enable the tachometer lines in [toolhead.cfg](config/toolhead/toolhead.cfg) and compare `CHECK_HOTEND_FAN` readings with the fan stopped and spinning. |

The optional sensor includes and tachometer settings start disabled. A connected filament detector uses the existing `PAUSE` macro when a fault is detected during a job. RPM reporting does not yet apply an automatic stall shutdown threshold. [Octopus V1 pin definitions](../AKS%20Voron%202.4R2/PrinterConfigs/config/config/mcu_definitions/main/BTT_Octopus.cfg) · [SB2240 V1 sample](https://github.com/bigtreetech/EBB/blob/master/EBB%20SB2240_2209%20CAN/sample-bigtreetech-ebb-sb-canbus-v1.0.cfg) · [Klipper configuration reference](https://www.klipper3d.org/Config_Reference.html#filament-sensors)

Pass `CHAMBER=45 CHAMBER_TIMEOUT=30` to opt in to a chamber wait. The bed supplies the heat. The macro waits before gantry leveling and turns off the heaters and print fans on timeout. The example temperature is adjustable for your build.

## Optional adaptive mesh

The default is the full configured mesh. For a later job, `PRINT_START ADAPTIVE=1` requests Cartographer's native adaptive mesh with a 10 mm margin. The slicer must emit object polygons before `PRINT_START`. Verify the ordering in an exported G-code file before using it. If the macro lacks usable polygons for any object, it runs the full mesh instead. The fixed Y4 prime line stays off for adaptive requests, so check the slicer's priming path separately. [Cartographer mesh parameters](https://docs.cartographer3d.com/cartographer-probe/reference/macros-reference/#bed_mesh_calibrate)

## Input-shaper commissioning

The input-shaper config uses the ADXL345 on the SB2240 V1. BIGTREETECH's pin map gives the accelerometer chip select as PB12 and the extruder driver's chip select as PA15. Both use the same SPI2 hardware bus. The initial axis map is `z,-y,x` from the BIGTREETECH sample and GeminiAI. Confirm it matches the physical mounting. [BIGTREETECH SB2240 V1 configuration](https://github.com/bigtreetech/EBB/blob/master/EBB%20SB2240_2209%20CAN/sample-bigtreetech-ebb-sb-canbus-v1.0.cfg)

1. After Klipper connects to the configured MCUs, run `CHECK_ADXL` with the toolhead stationary. Expect one axis to measure roughly 9,800 mm/s² in magnitude under gravity, with the mapped Z axis dominant. Confirm X and Y by checking the mounting orientation. Check the noise reading before starting a sweep.
2. After endstop, motor direction, and Cartographer scan checks, home the machine and clear the bed. Run `CALIBRATE_SHAPER AXIS=X` and `CALIBRATE_SHAPER AXIS=Y` separately for the first calibration. The test point is X175 Y175 Z20. The initial sweep uses 5–120 Hz at 25 mm/s² per Hz. Stop the test if motion looks abnormal.
3. Review the recommendations for both axes and use `SAVE_CONFIG` to record the measured values and restart Klipper. Compare the acceleration recommendations with your configured `max_accel`. Saving the shaper results does not change that limit.

The repository contains the sensor and test settings. Measured frequencies and live ADXL345 results are pending. [Klipper resonance measurement guide](https://www.klipper3d.org/Measuring_Resonances.html)

## Wiring comparison

The Siboor diagram shows an Octopus Pro and an RP2040 EBB. Use the printed connector labels and jumper settings for your Octopus V1 and STM32 SB2240 V1. The Octopus motor sockets 0–5 and their step, direction, enable, and driver pins match the Siboor 350 mm Cartographer config. [BIGTREETECH Octopus V1](https://github.com/bigtreetech/docs/blob/master/docs/Octopus.md)

| Connection | Octopus V1 | Reference |
| --- | --- | --- |
| Bed SSR control and bed thermistor | HE1 / PA3 and TB / PF3 | Siboor 350 mm config and AKSConfig |
| Y endstop | STOP1 / PG9 | Siboor 350 mm config and AKSConfig |
| Nevermore and controller fans | FAN0 / PA8, FAN1 / PE5, FAN2 / PD12 | Siboor wiring and Octopus V1 pin map |
| Exhaust | FAN3 / PD13 | Siboor wiring and Octopus V1 pin map |
| 24 V Raspberry Pi 3 fan | FAN4 / PD14 | Added on this build |

The SB2240 uses X STOP / PB6, hotend heater PB13, part fan PA1, hotend fan PA0, and RGB PD3. The owner photo identified two sensor wires in the four-pin RTD socket. The active hotend sensor config uses **MAX31865 / PA4 / SPI1** with PT1000 nominal resistance 1000 ohms, reference resistance 4300 ohms, and two wires. The latest startup reports a disconnected RTD input. Verify selectors 1 ON, 2 ON, 3 OFF, 4 ON and sensor continuity before heating. [BIGTREETECH SB2240 V1 sample](https://github.com/bigtreetech/EBB/blob/master/EBB%20SB2240_2209%20CAN/sample-bigtreetech-ebb-sb-canbus-v1.0.cfg)
