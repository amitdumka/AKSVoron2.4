# CAN and USB identifiers

**Active maintenance mode, 30 December 2026** — Only the Octopus entry is loaded through `config/mcu/octopus.cfg`. The historical `can.cfg` below is retained for the full-printer reference. The ordered EBB36 Gen 2 has no verified UUID and is disabled. See [MAINTENANCE_MODE.md](MAINTENANCE_MODE.md).

**Current stop point** — Read [RESUME_AT_HOME.md](RESUME_AT_HOME.md) before hardware work. The SB2240/SB0000 assembly is suspected damaged and must remain unpowered. The Pi display remains white with recurring undervoltage. Firmware and identity records below describe previously verified devices.

Verified on the live printer on 29 December 2026. All application MCUs use `can0` at 1,000,000 bit/s. The Octopus connects to the Pi by USB and provides the CAN bridge.

| Device | Klipper section | Verified CAN UUID | Running firmware |
| --- | --- | --- | --- |
| Octopus V1, STM32F446 | `[mcu]` | `9eebd89dce01` | Klipper `v0.14.0-20-g57330fa0` |
| SB2240 V1, STM32G0B1 | `[mcu sb2240]` | `3ecfebf09431` | Klipper `v0.14.0-20-g57330fa0` |
| Cartographer V4 AIO, STM32G431 | `[mcu cartographer]` | `5af4f2cf6ba3` | `CARTOGRAPHER 6.3.0` |

Direct MCU identification and Klipper startup logs establish these values. They supersede the historical Octopus `319319024e88` and toolhead `7f4959a3c4f6` values in AKSConfig. Active entries are in [can.cfg](config/mcu/can.cfg).

## USB application and recovery identities

| Device and mode | USB VID/PID | Persistent identity | Purpose |
| --- | --- | --- | --- |
| Octopus USB-to-CAN application | `1d50:606f` | USB serial `35003A000450534E4E313020` | Exposes `can0` through `gs_usb`. No serial path is used in `printer.cfg`. |
| Octopus Katapult USB bootloader | `1d50:6177` | `/dev/serial/by-id/usb-katapult_stm32f446xx_35003A000450534E4E313020-if00` | Verified USB update path, application start `0x08008000`. |
| SB2240 STM32 ROM DFU | `0483:df11` | DFU serial `2050394B5542`, selected with `dfu-util -S 2050394B5542` | Verified USB update path. Application starts at `0x08000000`, with no bootloader offset. No CAN bootloader was found. |
| Cartographer former USB application | Historical USB mode | `/dev/serial/by-id/usb-Cartographer_stm32g431xx_5E0049000C50315447313620-if00` | Historical identification only. The probe currently uses CAN, so this path is not expected to exist. |

USB bus/device numbers and `/dev/ttyACM0` can change. Use the persistent identities above. STM32 DFU VID/PID `0483:df11` is shared between devices, so select the target serial as well.

## Discovery

With Klipper stopped, inspect unassigned CAN nodes using the following command.

```sh
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
```

The query lists unassigned devices. Devices assigned by Klipper or a diagnostic session may be absent. Distinguish `Application: Klipper` from `Application: CanBoot` before treating a node as an application MCU.

The Pi uses `/etc/systemd/network/25-can.network` with `Name=can*`, `BitRate=1M`, and `RequiredForOnline=no`. Recheck the interface after a USB bridge update. Use `lsusb` and `ls -l /dev/serial/by-id/` for USB discovery.

See [firmware and resume notes](FIRMWARE_AND_RESUME.md) for build settings, backups and the remaining extruder sensor fault.
