# Octopus-only maintenance mode

Latest handoff: [motor checks paused for mechanical work](MOTOR_CHECK_RESUME.md). Normal maintenance was restored after the isolated Z2 test; pulley/belt engagement and Z directions still require physical verification.

Verified live on 30 December 2026. The owner has ordered an **EBB36 Gen 2 CAN** replacement for the burnt SB2240. The new board is not yet identified or enabled.

## Current active configuration

`printer.cfg` includes only `config/profiles/maintenance.cfg`. Klipper reached **ready** with this profile, without a missing toolhead MCU error. Ready here means the monitoring profile is running; it does not mean the printer is commissioned or able to print.

| Component | Maintenance state |
| --- | --- |
| Octopus V1 | Active, CAN UUID `9eebd89dce01` on `can0` at 1 Mbit/s |
| Hotend PT1000 | Read-only sensor `hotend_t0`, Octopus T0 / PF4, 4700-ohm pull-up |
| Bed thermistor | Read-only sensor `bed_monitor`, TB / PF3, ATC Semitec 104GT-2 |
| Host and Octopus temperatures | Active monitoring |
| Pi cooling fan | Retains automatic host-temperature control on PD14 |
| Burnt SB2240 and SB0000 | Disconnected and not loaded |
| Ordered EBB36 Gen 2 | Disabled template, UUID unknown |
| Cartographer | Not loaded in this temporary profile |
| Heaters, extruder, steppers and print macros | Not configured |

The runtime settings and heater list were checked. Only `mcu` was present, and `available_heaters` was empty. No heating or motion commands were sent during this sensor-profile verification. The new sensor is not an extruder or heater object.

## Sensor result

The owner confirmed the hotend temperature sensor was moved to **T0**, next to the bed input. The Octopus-only diagnostic returned repeated readings of **23.54–23.60 °C**, ADC fraction **0.188523**, and resistance **1091.905 ohms** using the standard 4700-ohm pull-up. This is consistent with PT1000 at room temperature. A PT100 would have a much lower room-temperature resistance. Full temperature calibration has not been performed.

After deployment, `hotend_t0` read about **23.7 °C** and `bed_monitor` about **24.2 °C**. This supersedes the earlier unsuccessful MAX31865 tests on the suspect SB2240. Do not reconnect that board to repeat those tests.

The optional historical chamber sensor file also uses PF4. It is not loaded. Do not enable it while `hotend_t0` occupies T0/PF4. Select and verify a separate input if a chamber sensor is later fitted.

## Files and rollback evidence

- `printer-sb2240-reference.cfg` preserves the former full printer configuration at the same directory level as `printer.cfg`, so its relative includes remain intact. It is not included by the active profile. Do not enable it with the burnt board connected.
- The Pi configuration before this transition was archived as `/home/pi/aks-backups/before-octopus-maintenance-20261230.tgz`.
- `config/toolhead/ebb36_gen2.cfg` is intentionally excluded in `printer.cfg`. It contains a placeholder UUID and a manufacturer pin reference, with only MCU and onboard temperature sections prepared. It does not configure a heater or motor.
- The normal UI hides unavailable homing, parking, extrusion, lighting and input-shaper actions. The title bar includes `hotend_t0`, `bed_monitor` and host temperature, and a maintenance-status macro explains the profile.

The prior firmware, USB recovery identifiers and backups remain documented in [FIRMWARE_AND_RESUME.md](FIRMWARE_AND_RESUME.md) and [CAN_IDs.md](CAN_IDs.md).

## When the EBB36 Gen 2 arrives

Verify the actual board revision, wiring, supply and mount before connecting it. Use its new CAN UUID. The manufacturer specifies STM32G0B1, 8 MHz crystal and CAN on PB12/PB13; verify the installed bootloader offset rather than reusing the burnt board's no-offset firmware image.

Port the full printer configuration deliberately. Gen 2 uses TMC2209 UART and LIS2DW, with different heater, fan, motor and endstop pins from SB2240. The old X endstop was on SB2240 PB6 and must be rewired and remapped. Decide whether the hotend sensor will stay on Octopus T0 or move to EBB36 TH before enabling any heater.

Keep the maintenance profile until the new MCU and all required hardware are verified. The EBB36 template alone does not restore printing. Recheck sensor response, wiring and heater controls before any heating, and endstops/motor directions before motion. The earlier display/power fault remains a separate issue; a ready maintenance profile does not establish stable power or a working physical panel.

## Later X/Y diagnostic

The owner confirmed TMC2209 X/Y drivers. The separate motor diagnostic verified UART and enable signals, then ran short supervised checks, but the owner reported no physical movement. Sensor-only maintenance was restored afterward. See [diagnostic notes](diagnostics/README.md) before retrying; the motor test remains unsuccessful.
