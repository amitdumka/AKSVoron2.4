# AKS Voron 2.4

Custom Voron 2.4 R2, 350 mm X/Y with a 340 mm Z software limit selected from Siboor's 350 mm configuration, using parts from several vendors. The Siboor Voron 2.4 August release is a reference for the build; the installed parts and wiring below define this printer. The new Klipper configuration is in [`../AKSVoronNix`](../AKSVoronNix/SETUP.md).

## Part List of Major Components

## Motion System

### Stepper Motors

| Position | Installed part | Configuration note |
| --- | --- | --- |
| A and B | [LDO NEMA 17 LDO-42STH48-2504AH](https://dc3d.in/shop/voron-v2-4-parts/ldo-nema-17-stepper-motor-ldo-42sth48-2504ah/) | 1.8° step angle, 200 full steps/revolution, 2.5 A/phase motor rating. X/Y use TMC2240 drivers. Confirm motor wiring and tune driver current on the machine. |
| Z0, Z1, Z2, Z3 | Bholonath stepper motors, Pune, India | Four motor Voron 2.4 gantry. Exact model, rated current, and pulley sizes need checking. Existing AKSConfig uses 80:16 gearing. |

### Endstops

| Axis | Installed part | Configuration note |
| --- | --- | --- |
| X | [Omron D2F-01L microswitch](https://dc3d.in/shop/voron-v2-4-parts/omron-microswitch-d2f-01l/) | Owner confirmed SB2240 X STOP / STOP1 connection. SB2240 V1 maps it to PB6. Verify switch polarity with `QUERY_ENDSTOPS`. |
| Y | [Omron SS-5GL limit switch](https://robu.in/product/3d-printer-limit-switch-endstop-omron-ss-5gl/) | Owner confirmed connection to Octopus. Draft config maps it to PG9; verify the connector and polarity with `QUERY_ENDSTOPS`. |
| Z | Cartographer touch | No physical Z switch is selected in the new configuration. Calibrate touch before Z homing. |

## Hotend & Toolhead

### Hotend

| Item | Installed part |
| --- | --- |
| Hotend | Phaetus Dragon normal flow |
| Nozzle | 0.4 mm per existing configuration; confirm fitted nozzle |
| Heater | 24 V, 65 W, 6 × 15 mm cartridge |
| Temperature sensor | PT1000 cartridge; connected directly to the SB2240 sensor input in the draft configuration |

### Extruder: Clockwork 2

- [novo3D 36 mm round NEMA 14 motor](https://novo3d.in/nema14-stepper-motor/), SKU **G4 004**, with a 1 m cable, 1.8° step angle, and an integrated 10 tooth gear. This is the CW2 motor identified by the owner.
- The existing configuration uses a 50:10 gear ratio and an uncalibrated 22.6789511 mm rotation distance. Confirm gear fit and calibrate extrusion on the assembled toolhead.
- The seller page conflicts on rated current: its description/specification text says **0.5 A**, while its product attributes and seller answer say **1 A**. Confirm the marking or datasheet before increasing driver current. The draft config uses a provisional 0.45 A for the SB2240 TMC2240.

### Toolhead Board: SB2240

- BIGTREETECH EBB SB2209/SB2240 CAN V1.0 for Voron StealthBurner, purchased option **EBB 2240**, SKU **BTT-CAN2240-V1**.
- Connected by CAN. The exact CAN UUID and board revision must be verified on the printer.
- Existing files contain mixed SB2209/SB2240 pin names; the new configuration uses the SB2240 V1 pin map.
- [Stealthburner RGBW LED Set](https://dc3d.in/shop/voron-v2-4-parts/stealthburner-rgbw-led-set/). Siboor's 350 mm config uses three LEDs in GRBW order; the new SB2240 config maps them to PD3. Check the physical count and wiring.

### Bed Leveling

- [Cartographer Probe V4 AIO USB & CAN](https://dc3d.in/shop/voron-v2-4-parts/cartographer-probe-v4-aio-usb-can/), connected by **CAN** and used for touch Z homing, gantry leveling, and bed mesh.
- The product ships with USB firmware by default, so confirm that this unit has CAN firmware before using the CAN configuration.
- A separate [silicone nozzle brush, Type 1](https://dc3d.in/shop/voron-v2-4-parts/silicone-nozzle-brush-for-bambu-a1-a1-mini-3d-printer/?attribute_model=Type+1) was purchased for cleaning. Measure its installed position before adding a cleaning macro.
- The older BIGTREETECH Eddy probe files are superseded by this part.

## Heated Bed

- **350 × 350 mm bed** with a [300 × 300 mm silicone heater pad](https://dc3d.in/shop/voron-v2-4-parts/high-quality-silicone-heater-300x300mm/), **220 V AC, 600 W**, product SKU **DC-992**. The smaller heater pad is intentional for this Voron 2.4 build.
- The installed bed sensor is **ATC Semitec 104GT-2**, confirmed by the owner. The Siboor 350 mm Cartographer config and AKSConfig both map the Octopus bed control to **PA3 (HE1)** and this sensor to **PF3 (TB)**. Verify its ambient reading before heating.
- Confirm the SSR, mains wiring, grounding, fuse, and Octopus control wire before power up. An older, conflicting note lists PA1.

## Filter and Cooling

- Nevermore filter is installed. The draft config assigns its fan to Octopus PA8, matching AKSConfig and Siboor; confirm the actual connector.
- Both electronics controller fans are installed on Octopus FAN1/PE5 and FAN2/PD12, as confirmed by the owner.
- Exhaust fan is installed as shown in the Siboor diagram: Octopus FAN3 / PD13. `PRINT_START` sets its speed from the slicer's `MATERIAL` value: PLA 100%, PETG 60%, TPU/TPE 50%, ABS/ASA/PC/PA/NYLON 10%, and unknown materials 30%. These are adjustable starting values. `PRINT_END` turns it off. The slicer must send `MATERIAL`, such as `PRINT_START BED=60 EXTRUDER=210 MATERIAL=PLA`.
- A 24 V Raspberry Pi cooling fan is installed on **Octopus V1 FAN4 (PD14)**, next to exhaust FAN3 (owner confirmed). Set FAN4's voltage selector to 24 V and confirm polarity. [`pi_fan.cfg`](../AKSVoronNix/config/fans/pi_fan.cfg) is included for Pi 3 host temperature control.
- The attached Siboor wiring diagram shows an **Octopus Pro (446)**. Follow connector labels on the actual Octopus V1 for this printer.

## Controller Boards

| Role | Board / connection | Remaining setup |
| --- | --- | --- |
| Main controller | BIGTREETECH Octopus V1, the only mainboard | Owner confirmed CAN UUID `319319024e88` on `can0`. An older PrinterConfigs value `9eebd89dce01` is superseded. Confirm SPI wiring and bed SSR control pin. |
| Host computer | Raspberry Pi 3 | Host for Klipper and `temperature_host` sensing; exact Pi 3 variant and CAN adapter are not yet recorded. |
| Toolhead controller | BIGTREETECH EBB SB2240 CAN V1.0 | AKSConfig records CAN UUID `7f4959a3c4f6`; confirm connector assignments. |
| Probe controller | Cartographer V4 AIO on CAN | Confirm CAN firmware, CAN UUID, and measured X/Y offsets. |

## Configuration

The root `printer.cfg` loads subsystem files from `config/`. The Octopus and SB2240 UUIDs come from AKSConfig and are listed in [CAN_IDs.md](../AKSVoronNix/CAN_IDs.md). Enter the Cartographer V4 AIO UUID in [config/mcu/can.cfg](../AKSVoronNix/config/mcu/can.cfg). The installation steps and Octopus V1 wiring comparison are in [SETUP.md](../AKSVoronNix/SETUP.md).

See [Macros.md](../AKSVoronNix/Macros.md) for print start and end, pause and resume, filament changes, Nevermore, and StealthBurner lighting.

See [Host setup](../AKSVoronNix/HOST_SETUP.md) for the **AKS Voron** KlipperScreen name, Moonraker baseline, and Klipper UI configuration.
