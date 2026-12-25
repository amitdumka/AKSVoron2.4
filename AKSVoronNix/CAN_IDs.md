# CAN bus IDs

| Device | Klipper section | CAN UUID | Status | Source |
| --- | --- | --- | --- | --- |
| BIGTREETECH Octopus V1 mainboard | `[mcu]` | `319319024e88` | Owner confirmed | `AKSConfig/printer.cfg` |
| BIGTREETECH EBB SB2240 toolhead | `[mcu sb2240]` | `7f4959a3c4f6` | Owner identified AKSConfig as the CAN ID source | `AKSConfig/config/hotend/hotend.cfg` (`[mcu Toolhead]`) |
| Cartographer V4 AIO probe | `[scanner]` | **Pending** | Generate/read from the installed CAN device | `AKSConfig/printer.cfg` leaves this blank |

All configured devices use the `can0` CAN interface. The new config uses `sb2240` as the toolhead MCU name; AKSConfig called the same role `Toolhead`. MCU names in Klipper are local labels and do not change the CAN UUID.

To discover an unassigned CAN device on the printer host, use the Klipper CAN query command shown in AKSConfig:

```sh
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
```

Identify which device produced the returned ID before entering it in `cartographer.cfg`. An older `PrinterConfigs` file lists different Octopus and toolhead IDs; the AKSConfig values above are the ones selected for this build.
