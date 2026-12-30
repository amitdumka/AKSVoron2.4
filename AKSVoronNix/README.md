# AKS Voron configuration

**Latest pause:** [Motor results and resume instructions](MOTOR_CHECK_RESUME.md). The owner is checking pulley attachment and belt tension. Z1's shaft turned without its pulley/belt. Maintenance mode is restored; wait for the owner before more motion. GPIO power wiring was changed and the latest motor-test checks had no active undervoltage; historical flags remain. The physical display has not been reconfirmed.

**Current mode, verified 30 December 2026** — [Octopus-only maintenance](MAINTENANCE_MODE.md) is active and Klipper is ready for temperature monitoring. The hotend PT1000 on T0 reads about 23.7 °C and the bed sensor about 24.2 °C. Heaters and motors are not configured. The burnt SB2240 and ordered EBB36 Gen 2 are disabled.

The modular configuration is [printer.cfg](printer.cfg), with subsystem files in `config/`. The Pi is `192.168.11.73`, hostname `AKSVoron`, SSH user `pi`.

**Start with [RESUME_AT_HOME.md](RESUME_AT_HOME.md).** The SB2240/SB0000 assembly developed a suspected electrical fault with excessively hot ICs. Keep those boards disconnected from power. The Pi's physical display remains white, with recurring undervoltage despite a normally rendered software image. Replacement and power/display diagnosis take priority over the historical sensor tests below.

Live commissioning on 29 December 2026 verified these connections.

| Device | CAN UUID | Application |
| --- | --- | --- |
| Octopus V1 USB-to-CAN bridge | `9eebd89dce01` | Klipper `v0.14.0-20-g57330fa0` |
| SB2240 toolhead | `3ecfebf09431` | Klipper `v0.14.0-20-g57330fa0` |
| Cartographer V4 AIO | `5af4f2cf6ba3` | `CARTOGRAPHER 6.3.0` |

All application MCUs use `can0` at 1 Mbit/s. The Octopus connects to the Pi by USB and provides that interface. The probe's former USB serial path is historical.

Before the hardware fault, all three MCUs connected. The four-pin RTD socket led to the current two-wire PT1000 / MAX31865 configuration on SB2240 PA4 / SPI1. Sensor-only tests reported `MAX31865 RTD input is disconnected`. Both heater targets and powers remained zero. Later SB2240 and Cartographer communication was lost. These settings are a commissioning record and require porting before an EBB36 replacement can be used.

- [Firmware and resume notes](FIRMWARE_AND_RESUME.md) record exact build settings, backups, verification and pending checks.
- [CAN and USB identities](CAN_IDs.md) distinguish application devices from recovery modes.
- [Specifications](Specifications.md) record hardware and remaining measurements.
- [Setup](SETUP.md), [host setup](HOST_SETUP.md), and [macros](Macros.md) cover commissioning and operation.

AKSConfig, GeminiAI, PrinterConfigs and Siboor are historical reference trees. Their older IDs are superseded by the verified values above.
