# CAN bus IDs

| Device | Klipper section | CAN UUID | Status | Source |
| --- | --- | --- | --- | --- |
| BIGTREETECH Octopus V1 mainboard | `[mcu]` | `319319024e88` | Owner confirmed | `AKSConfig/printer.cfg` |
| BIGTREETECH EBB SB2240 toolhead | `[mcu sb2240]` | `7f4959a3c4f6` | Owner identified AKSConfig as the CAN ID source | `AKSConfig/config/hotend/hotend.cfg` (`[mcu Toolhead]`) |
| Cartographer V4 AIO probe | `[mcu cartographer]` | Not used (USB) | USB detected on Pi 192.168.11.73 | `/dev/serial/by-id/usb-Cartographer_stm32g431xx_5E0049000C50315447313620-if00` |

The Octopus and SB2240 use `can0`. Cartographer currently uses USB. The new config uses `sb2240` as the toolhead MCU name; AKSConfig called the same role `Toolhead`. MCU names in Klipper are local labels and do not change the CAN UUID.

To discover an unassigned CAN device on the printer host, use the Klipper CAN query command shown in AKSConfig:

```sh
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
```

Only change Cartographer to CAN after deliberately changing its firmware and wiring. The Octopus and toolhead use the AKSConfig values above.
