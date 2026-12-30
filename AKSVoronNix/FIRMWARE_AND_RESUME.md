# Firmware and resume notes

**Update, 30 December 2026** — See [MAINTENANCE_MODE.md](MAINTENANCE_MODE.md) for the current active profile. The hotend sensor works as PT1000 on Octopus T0/PF4. Klipper reaches ready with only the Octopus loaded, with no heater or motor objects. EBB36 Gen 2 CAN has been ordered and its template is disabled pending identification. The SB2240 remains burnt and disconnected.

Firmware versions were verified on the live printer on 29 December 2026, followed by sensor and hardware diagnostics. **Read [RESUME_AT_HOME.md](RESUME_AT_HOME.md) first.** Subsequent excessive IC heating and loss of LEDs indicate a suspected SB2240/SB0000 electrical fault. Keep those boards unpowered. The physical display remains white with recurring Pi undervoltage. The firmware record below predates that hardware failure.

## Host

- Raspberry Pi `192.168.11.73`, hostname `AKSVoron`, SSH user `pi`.
- Active configuration `/home/pi/printer_data/config/printer.cfg`, with `config/` alongside it.
- Klipper source `/home/pi/klipper`, commit `57330fa0a5b9e7d8ea73984a616f0a9f91470476`.
- Python environments `/home/pi/klippy-env`, `/home/pi/moonraker-env`, and `/home/pi/.KlipperScreen-env`.
- Debian 12 Bookworm, booted kernel `6.12.119+rpt-rpi-v8`.
- Moonraker `v0.11.0-39`, KlipperScreen `v0.4.8-70`, Cartographer plugin `1.11.0`, Mainsail `v2.20.0`.
- Original Raspberry Pi 7-inch DSI display at 800×480 using `vc4-kms-dsi-7inch`. The owner confirmed a visible menu without flicker after the display work.

No passwords or authentication secrets are stored in this repository. [CAN_IDs.md](CAN_IDs.md) records current CAN and USB recovery identities.

## Verified firmware layout

| Setting | Octopus V1 | SB2240 V1 | Cartographer V4 AIO |
| --- | --- | --- | --- |
| MCU | STM32F446 | STM32G0B1 | STM32G431 |
| Running application | Klipper `v0.14.0-20-g57330fa0` | Klipper `v0.14.0-20-g57330fa0` | `CARTOGRAPHER 6.3.0` |
| Crystal | 12 MHz | 8 MHz | Manufacturer firmware |
| Application address | `0x08008000` | `0x08000000` | `0x08002000` |
| Bootloader offset | 32 KiB, verified through Katapult | None, verified from original flash vectors | 8 KiB, verified through CanBoot/Katapult |
| Communication | USB PA11/PA12 bridge, CAN PD0/PD1 at 1 Mbit/s | CAN PB0/PB1 at 1 Mbit/s | Manufacturer CAN 1M full firmware |
| Update method used | Katapult through USB serial | STM32 ROM DFU through USB | CanBoot/Katapult through CAN |

The SB2240 application originally started at address zero, and no CAN bootloader responded. The prepared 8 KiB-offset build was replaced with a no-offset build before flashing. Use the no-offset build for this board's current layout. Installing a different bootloader would require a deliberate layout change.

Cartographer 6.5.0 was flashed successfully during the earlier update, after which the owner flashed 6.3.0. Direct identification and the latest full Klipper startup report **6.3.0**. Downloaded firmware files do not establish the running version. The historical [Cartographer note](castograoherresult.md) is retained for context.

## Builds and verification

| Item | Path on the Pi |
| --- | --- |
| Octopus build config | `/home/pi/aks-firmware/octopus-verified.config` |
| Octopus application | `/home/pi/aks-firmware/octopus-verified-build/klipper.bin` |
| SB2240 final build config | `/home/pi/aks-firmware/sb2240-no-bootloader.config` |
| SB2240 final application | `/home/pi/aks-firmware/sb2240-no-bootloader-build/klipper.bin` |
| SB2240 original flash backup | `/home/pi/aks-firmware/sb2240-before-update-128k.bin` |
| SB2240 application readback | `/home/pi/aks-firmware/sb2240-readback.bin` |
| Cartographer firmware files | `/home/pi/cartographer_firmware/firmware/v4/firmware/` |

The Octopus flash passed Katapult verification. The SB2240 application was read back through DFU and compared byte-for-byte with the new binary. Both SB2240 application files have SHA-256 `0f50368fc6fd8fe8c84e1e1cd57937b6ac0b08af4a687c8c28d241e834549b02`.

Local final controller binaries, configs and SB2240 backup/readback are in `C:\Users\amitn\AKSVoron-backups\firmware-20261229`. The final SB2240 files are `sb2240-v0.14.0-20.bin`, `sb2240.config`, `sb2240-original-128k.bin`, and `sb2240-verified-readback.bin`.

The original Pi configuration was backed up locally under `C:\Users\amitn\AKSVoron-backups\20261226-170415`. The old active tree was archived at `/home/pi/aks-backups/20261226-172144-old-config`. A configuration/database archive is `/home/pi/aks-backups/20261226-170457/printer-data.tgz`. These contain historical settings.

For SB2240 USB recovery, the board used its documented USB-only power setup with CAN/24 V disconnected. Holding BOOT while pressing and releasing RESET exposed DFU serial `2050394B5542`. After verification, it was power cycled, the VUSB jumper was removed, and CAN was reconnected. Follow the board's power-jumper instructions when changing modes.

## Resume from the extruder sensor fault

All three MCUs connected during the startup following firmware updates. Both controllers matched the Pi's Klipper version. Klipper then entered **shutdown** with `MCU 'sb2240' shutdown: ADC out of range`, naming the `extruder` sensor. Later hardware faults and missing CAN responses supersede that connection state.

The initial direct PT1000 / PA3 configuration produced a physically impossible reading. The owner's photo then identified two sensor wires in the middle pins of the four-pin RTD socket. The configuration was changed to `sensor_type: MAX31865`, chip select `sb2240:PA4`, `spi_bus: spi1`, `rtd_nominal_r: 1000`, `rtd_reference_r: 4300`, and `rtd_num_of_wires: 2`. Limits remain 0–300 °C. The next sensor-only startup reported `Max31865 RTD input is disconnected` and shut down. Both heater targets and powers remained zero, with the hotend heater physically disconnected. No heating, motion or calibration tests were performed.

BIGTREETECH specifies selector positions **1 ON, 2 ON, 3 OFF, 4 ON** for two-wire PT1000. A later photo appeared correct, but the disconnected-input fault persisted. No sensor resistance reading was supplied. A PT100 diagnostic was attempted separately and was inconclusive when SB2240 lost CAN communication. Resolve the electrical fault before further tests on this board. Manufacturer guide: [SB2240 sensor settings](https://global.bttwiki.com/EBB%202240%202209%20CAN.html#100k-ntc-or-pt1000-settings).

After correcting the connection or configuration, verify plausible ambient readings. A firmware restart is needed to clear shutdown. Recheck startup and heater targets before continuing [commissioning](SETUP.md). Probe calibration, motor directions, endstop polarity, gantry geometry, PID and extrusion calibration remain pending.

Earlier boots showed undervoltage, DSI contention and touch I/O errors. Later display checks again showed active undervoltage, `throttled=0x50005`. Reducing brightness to 128 temporarily cleared active flags, but they returned and the panel remained white. The Pi uses an owner-reported 5 A buck converter. Test the Pi and panel with a known-good supply and inspect the ribbon with all power disconnected.

Read-only status checks follow.

```sh
curl -fsS http://127.0.0.1:7125/printer/info
curl -fsS 'http://127.0.0.1:7125/printer/objects/query?extruder&heater_bed'
grep "Loaded MCU" ~/printer_data/logs/klippy.log | tail -3
vcgencmd get_throttled
```
