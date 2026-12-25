# AKS Voron 2.4 R2 configuration setup

Keep `printer.cfg` at the root of the printer's Klipper config directory and copy the `config/` tree alongside it. Back up the Pi's existing configuration first, including any interface includes and saved calibration. The Cartographer CAN UUID is the only required placeholder in these files. The current Cartographer plugin, compatible V4 AIO CAN firmware, and hardware commissioning are also needed.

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

- `printer.cfg` holds printer limits and includes the subsystem files.
- `config/mcu/can.cfg` holds all three CAN IDs.
- `config/motion/` holds the steppers, drivers, endstops, and gantry leveling.
- `config/toolhead/` holds the SB2240 extruder, PT1000, fans, and LEDs.
- `config/probe/` holds the Cartographer V4 AIO, safe Z homing, and bed mesh.
- `config/heatbed/` holds the bed heater and temperature sensor.
- `config/fans/` holds the Nevermore, electronics, exhaust, and Pi fans.
- `config/macros/` holds print, pause/resume, filament, and accessory controls. See [Macros.md](Macros.md) for commands and notes on merging with existing interface macros.
- `Specifications.md`: hardware evidence and remaining questions.
- `CAN_IDs.md`: selected Octopus and SB2240 IDs; Cartographer ID pending.

## Startup and hardware checks before printing

1. Enter the probe's CAN UUID in [config/mcu/can.cfg](config/mcu/can.cfg). The Octopus and SB2240 IDs are already set. On the Raspberry Pi, use the current Cartographer plugin and compatible V4 AIO CAN firmware. [Cartographer Klipper setup](https://docs.cartographer3d.com/cartographer-probe/installation-and-setup/software-configuration/klipper-setup/)
2. Verify the SB2240 board revision and pin map: X switch PB6, extruder step/dir/enable PD0/PD1/PD2, heater PB13, PT1000 PA3, fans PA1/PA0, and TMC2240 SPI pins. The `AKSConfig` hotend file uses EBB pin names that do not match the SB2240 V1 map in `PrinterConfigs`.
3. Verify Octopus X/Y TMC2240 chip selects PC4/PD11 and shared SPI PA5/PA7/PA6. The LDO-42STH48-2504AH motor rating is 2.5 A/phase, which is not a command to set Klipper run current to 2.5 A. Tune the draft 0.8 A setting for the drivers, cooling, and machine. Confirm the installed Z drivers are TMC2209 and the Bholonath motor current limit before changing 0.8 A.
4. The owner confirmed the bed sensor is `ATC Semitec 104GT-2`; check that it reads ambient temperature correctly before heating. Siboor's 350 mm Cartographer config and AKSConfig both assign Octopus PA3 (HE1) to the bed SSR control and PF3 (TB) to the bed sensor; verify the actual wires. An older note lists PA1 for the bed. Check SSR rating, mains wiring, grounding, and fuse.
5. The owner confirmed the Omron D2F-01L X switch is plugged into SB2240 X STOP / STOP1. The SB2240 V1 map assigns this to PB6, matching the draft. The Omron SS-5GL Y switch connects to Octopus and is mapped to PG9 from AKSConfig/Siboor. Check polarity with `QUERY_ENDSTOPS`, then test each motor direction with small moves and confirm Z motor order before quad gantry leveling.
6. Measure the Cartographer X/Y offsets. The file starts with 0 and 21 mm from AKSConfig. Complete scan calibration before using `G28 Z` or quad gantry leveling, then calibrate touch before testing the print macro. Check probe reach and clearance near the 340 mm Z limit. [Cartographer calibration](https://docs.cartographer3d.com/cartographer-probe/installation-and-setup/software-configuration/touch-calibration/)
7. Confirm the CW2 motor's current rating from its marking or a reliable datasheet. The seller page says both 0.5 A and 1 A in different sections; the draft uses a provisional 0.45 A TMC2240 run current. Confirm gear fit, nozzle size, hotend fan operation, LED type/count, and fan voltage selectors. Nevermore is FAN0/PA8 and exhaust is FAN3/PD13 according to the owner's diagram. `PRINT_START` sets exhaust speed by `MATERIAL` and `PRINT_END` turns it off. Run heater PID calibration and extruder rotation distance calibration only after sensor readings are plausible.
8. The installed 24 V Raspberry Pi cooling fan uses Octopus V1 FAN4/PD14. Check the 24 V selector and polarity with power disconnected. The host temperature fan is enabled in `printer.cfg`.

## Exhaust material profiles

The slicer's start G-code passes the material name to `PRINT_START`, for example `PRINT_START BED=60 EXTRUDER=210 MATERIAL=PLA`. The starting speeds in `config/macros/print.cfg` are PLA 100%, PETG 60%, TPU/TPE 50%, ABS/ASA/PC/PA/NYLON 10%, and other materials 30%. Check that the fan spins at 10% and raise the low speed if it stalls. `PRINT_END` turns the exhaust off. Manual control uses `SET_FAN_SPEED FAN=exhaust SPEED=...`.

`G32` scan homes, levels the gantry, then scan homes Z again. `PRINT_START` waits for the nozzle to be at or below 140 °C, runs `CARTOGRAPHER_TOUCH_HOME`, scans the bed mesh, then heats the nozzle and draws the prime line. Clean the nozzle before touch. Automatic wiping requires the brush coordinates. [Cartographer print start sequence](https://docs.cartographer3d.com/cartographer-probe/installation-and-setup/software-configuration/print_start-template/)

## Wiring comparison

The Siboor diagram shows an Octopus Pro and an RP2040 EBB. Use the printed connector labels and jumper settings for your Octopus V1 and STM32 SB2240 V1. The Octopus motor sockets 0–5 and their step, direction, enable, and driver pins match the Siboor 350 mm Cartographer config. [BIGTREETECH Octopus V1](https://github.com/bigtreetech/docs/blob/master/docs/Octopus.md)

| Connection | Octopus V1 | Reference |
| --- | --- | --- |
| Bed SSR control and bed thermistor | HE1 / PA3 and TB / PF3 | Siboor 350 mm config and AKSConfig |
| Y endstop | STOP1 / PG9 | Siboor 350 mm config and AKSConfig |
| Nevermore and controller fans | FAN0 / PA8, FAN1 / PE5, FAN2 / PD12 | Siboor wiring and Octopus V1 pin map |
| Exhaust | FAN3 / PD13 | Siboor wiring and Octopus V1 pin map |
| 24 V Raspberry Pi 3 fan | FAN4 / PD14 | Added on this build |

The SB2240 uses X STOP / PB6, hotend heater PB13, part fan PA1, hotend fan PA0, and RGB PD3. The draft uses the **TH0 / PA3 direct PT1000 input**. Check the physical connector before heating. If the sensor is on the optional MAX31865 header, the config needs the MAX31865 settings instead. [BIGTREETECH SB2240 V1 sample](https://github.com/bigtreetech/EBB/blob/master/EBB%20SB2240_2209%20CAN/sample-bigtreetech-ebb-sb-canbus-v1.0.cfg)
