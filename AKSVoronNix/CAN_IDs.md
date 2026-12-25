# CAN bus IDs

| Device | Klipper section | CAN UUID | Status | Source |
| --- | --- | --- | --- | --- |
| BIGTREETECH Octopus V1 mainboard | `[mcu]` | `319319024e88` | Owner confirmed | `AKSConfig/printer.cfg` |
| BIGTREETECH EBB SB2240 toolhead | `[mcu sb2240]` | `7f4959a3c4f6` | Owner identified AKSConfig as the CAN ID source | `AKSConfig/config/hotend/hotend.cfg` (`[mcu Toolhead]`) |
| Cartographer V4 AIO probe | `[mcu cartographer]` | **Pending** | Discover the UUID on the installed CAN device | `AKSConfig/printer.cfg` leaves this blank |

All configured devices use the `can0` CAN interface. The new config uses `sb2240` as the toolhead MCU name; AKSConfig called the same role `Toolhead`. MCU names in Klipper are local labels and do not change the CAN UUID.

To discover an unassigned CAN device on the printer host, use the Klipper CAN query command shown in AKSConfig:

```sh
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
```

Identify the probe before entering its UUID in [config/mcu/can.cfg](config/mcu/can.cfg). The Octopus and toolhead use the AKSConfig values above.
