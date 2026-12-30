# Octopus sensor-only diagnostic

Latest motor results and the mechanical-work pause are recorded in [MOTOR_CHECK_RESUME.md](../MOTOR_CHECK_RESUME.md). All diagnostic motor profiles remain excluded from the normal `printer.cfg`; do not start them unattended.

`octopus-hotend-sensor.cfg` is a temporary profile for reading a suspected PT1000 connected to Octopus V1 T0 / PF4, next to bed input TB / PF3. It defines no heaters or motors and does not depend on SB2240 or Cartographer. It is not included by the production configuration.

This profile was first prepared while the Pi at `192.168.11.73` was unreachable. It subsequently measured about 23.6 °C and 1092 ohms on T0/PF4, consistent with PT1000. Confirm the socket label before running it, and stop the normal Klipper service before starting a separate diagnostic process. Keep the normal `printer.cfg` intact.

The PT1000 selection is a diagnostic assumption. A plausible room-temperature value alone does not establish the sensor type. Compare its raw ADC/resistance and response to a known temperature before selecting a permanent profile or enabling a heater. A PT100 needs its own conversion, and an open circuit cannot be corrected by selecting another sensor type.

The configured 4.7 kOhm pull-up assumes the standard Octopus V1 T0 input. Verify the actual board and any hardware modifications before interpreting the reading. The temperature limits here apply only to this sensor-only profile; the production heater limits are unchanged.

The deployed Octopus-only maintenance profile now monitors this sensor. No heating or movement is part of the temperature-only test.

## X/Y driver precheck

`octopus-xy-motor-check.cfg` is a separate, supervised motor-check profile using the saved Octopus X/Y pin map and corrected TMC2209 UART drivers. It is not included by `printer.cfg`. The owner confirmed clearance and observation for a short motor check on 30 December 2026.

Before any movement, `DUMP_TMC` was run for both drivers. Both returned `0xffffffff`, including IOIN version `0xff`, so SPI communication was not validated. No stepper-buzz or movement command was sent. The isolated process was stopped and the normal sensor-only maintenance profile restored. This was the initial pass using the historical TMC2240 assumption. The all-one register response does not establish genuine simultaneous overtemperature or short-circuit faults.

### TMC2209 correction and movement result

On 30 December 2026, the owner confirmed TMC2209 modules and 24 V power. The diagnostic and saved motion file were corrected to UART PC4 for MOTOR0/X and PD11 for MOTOR1/Y. Both drivers returned IOIN version `0x21`, and IFCNT advanced with register writes. Current remained at the saved 0.8 A setting.

With owner-confirmed clearance and supervision, standard 1 mm out-and-back STEPPER_BUZZ tests ran separately for X and Y. Both commands completed, followed by explicit driver disable. GSTAT was zero afterward. The owner reported that neither motor physically moved, so mechanical movement is **not verified**.

A subsequent stationary enable/read/disable test confirmed each driver ENN input went low while enabled, with no active GSTAT/DRV_STATUS fault reported. No further stepping commands were sent. Both motors were disabled and sensor-only maintenance restored. Confirm motor plugs actually occupy MOTOR0 and MOTOR1, motor coil wiring, and voltage at the dedicated motor supply before another supervised test. Do not hot-plug motor leads.
