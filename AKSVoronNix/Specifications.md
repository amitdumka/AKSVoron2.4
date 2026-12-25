# AKS Voron 2.4 R2 specifications

This is the hardware inventory for the custom built AKS Voron. It is based on the existing AKSConfig, GeminiAI, PrinterConfigs, and Siboor reference files. **A value in an old config is not proof that the part is installed.** Confirm the items marked *verify* before generating or using a live Klipper configuration.

## Configuration critical parts

| Assembly | Current evidence | Status / detail to verify |
| --- | --- | --- |
| Printer | Voron 2.4 R2, CoreXY, four motor Z gantry, 350 mm X/Y build size and 350 × 350 mm bed (owner confirmed); 340 mm Z limit from Siboor's 350 mm config (owner selected) | Check mechanical clearance before moving near Z maximum. |
| Main controller | BIGTREETECH Octopus V1 (owner confirmed as the only mainboard); owner confirmed CAN UUID `319319024e88` on `can0` | An older PrinterConfigs file records a different UUID, `9eebd89dce01`; the owner confirmed the AKSConfig value. The pictured Siboor Octopus Pro is a reference only. |
| Host / CAN adapter | Raspberry Pi 3 (owner confirmed) with CAN `can0` in the configs | Confirm exact Pi 3 variant, CAN adapter, bus wiring, and termination. |
| Toolhead controller | BIGTREETECH EBB SB2240 CAN V1.0, purchased option EBB 2240, SKU BTT-CAN2240-V1; AKSConfig records CAN UUID `7f4959a3c4f6` | Confirm exact PCB revision. Older files mix SB2209 pin names into this board. See `CAN_IDs.md`. |
| Probe | [Cartographer V4 AIO USB/CAN](https://dc3d.in/shop/voron-v2-4-parts/cartographer-probe-v4-aio-usb-can/) on CAN (owner confirmed); AKSConfig leaves scanner UUID blank | Product ships with USB firmware by default. Confirm CAN firmware, generate/read its CAN ID, and measure nozzle to coil offset. Old BTT Eddy files are superseded. |
| X/Y motors | Two [LDO-42STH48-2504AH NEMA 17 motors](https://dc3d.in/shop/voron-v2-4-parts/ldo-nema-17-stepper-motor-ldo-42sth48-2504ah/) (owner supplied purchase link); 1.8°, 200 full steps/revolution, rated 2.5 A/phase | Confirm wiring and pulley teeth. The 2.5 A motor rating is not a driver-current setting; tune TMC2240 current for the installation. |
| X/Y drivers | TMC2240 (owner confirmed), matching AKSConfig | Confirm SPI chip selects and safe running current for the exact LDO motors. |
| X/Y endstops | X: [Omron D2F-01L](https://dc3d.in/shop/voron-v2-4-parts/omron-microswitch-d2f-01l/) on SB2240 X STOP / STOP1 (owner confirmed); Y: [Omron SS-5GL](https://robu.in/product/3d-printer-limit-switch-endstop-omron-ss-5gl/) on Octopus (owner confirmed) | SB2240 V1 mapping makes X STOP / STOP1 = PB6. Draft Y pin is Octopus PG9. Check switch polarity with `QUERY_ENDSTOPS`. |
| Z motors and drive | Four Bholonath motors, Pune, India (owner confirmed); existing configs use 80:16 reduction and 40 mm belt rotation distance | Confirm motor model/current, pulley sizes, and Z motor order. |
| Z drivers | TMC2209 in AKSConfig and GeminiAI | Confirm driver chips and safe motor current. Existing files disagree: 0.8 A versus 1.2 A. |
| Z endstop / leveling | Cartographer touch for Z (owner confirmed), matching AKSConfig's virtual endstop approach | Calibrate touch and verify quad gantry point reachability before leveling. |
| Extruder | Clockwork 2 (CW2) with [novo3D 36 mm round NEMA 14 motor](https://novo3d.in/nema14-stepper-motor/), SKU G4 004 (owner confirmed); 1.8° step angle and integrated 10 tooth gear; existing configs use 50:10 gearing | Seller page conflicts on current rating: 0.5 A in description/specifications and 1 A in product attributes/Q&A. Confirm motor marking or datasheet. SB2240 has TMC2240 driver; calibrate rotation distance. |
| Hotend | Phaetus Dragon normal flow (owner confirmed), 0.4 mm nozzle in existing files | Confirm fitted nozzle diameter and maximum safe temperature. |
| Hotend heater | Purchased 24 V, 65 W, 6 × 15 mm cartridge | Confirm installed heater and toolhead heater wiring. |
| Hotend sensor | PT1000 (owner confirmed), matching purchase list and GeminiAI | Confirm direct thermistor input on SB2240 rather than MAX31865 wiring. |
| Bed heater / SSR | 350 × 350 mm bed with intentional [300 × 300 mm silicone heater pad](https://dc3d.in/shop/voron-v2-4-parts/high-quality-silicone-heater-300x300mm/), SKU DC-992, 220 V AC / 600 W | Siboor 350 mm config and AKSConfig both use Octopus PA3 (HE1) for SSR control. Confirm actual wire, SSR model, grounding, and fuse; an older note lists PA1. |
| Bed temperature sensor | ATC Semitec 104GT-2, confirmed by owner; Octopus PF3 (TB) in AKSConfig and Siboor 350 mm config | `config/heatbed/heatbed.cfg` uses this sensor type. Verify the sensor reading before heating. |
| Part cooling | Purchased GDSTime 5015, 24 V blower | Confirm installed fan count, toolhead pin, and voltage. |
| Hotend fan | Toolhead controlled fan is present in configs | Confirm model, voltage, and pin. |
| Filter / electronics fans | Nevermore on Octopus FAN0/PA8; two controller fans installed on FAN1/PE5 and FAN2/PD12; exhaust fan installed on FAN3/PD13 (owner confirmed) | `PRINT_START` controls exhaust from the slicer's `MATERIAL` value and `PRINT_END` turns it off. Confirm fan polarity, voltage selectors, and minimum running speed. The pictured Siboor Octopus Pro (446) is a reference; actual mainboard is Octopus V1. |
| Raspberry Pi cooling fan | 24 V fan installed and connected to Octopus V1 **FAN4 / PD14** (owner confirmed) | `config/fans/pi_fan.cfg` controls the fan from Raspberry Pi 3 host temperature. Check FAN4's 24 V selector and fan polarity before powering it. |
| Toolhead LEDs | Owner supplied [Stealthburner RGBW LED Set](https://dc3d.in/shop/voron-v2-4-parts/stealthburner-rgbw-led-set/) product link; Siboor 350 mm config uses three GRBW LEDs | Draft SB2240 config uses PD3, `chain_count: 3`, `color_order: GRBW`. Confirm wiring and physical LED count. |
| Nozzle cleaning | [Silicone nozzle brush, Type 1](https://dc3d.in/shop/voron-v2-4-parts/silicone-nozzle-brush-for-bambu-a1-a1-mini-3d-printer/?attribute_model=Type+1), purchased for this printer | Measure installed brush X/Y/Z and safe travel path before writing cleaning macros. |

## Other recorded parts

- GT2 80 tooth pulleys (four purchased), bearings, 2020/2040 extrusions, cable chain, PG7 gland, and frame connectors appear in the purchase records. These do not by themselves establish the assembled motion geometry.
- A 24/12 V to 5 V 5 A DC converter and Raspberry Pi camera cable were purchased. Confirm whether either is installed before adding related configuration.
- The owner identified the purchased 36 mm round NEMA 14 motor as the installed CW2 motor, superseding the older README note that it was extra.
- Siboor 300 and 350 mm printer files are **references**, not evidence that the AKS wiring or fitted parts match them.

## Source priority for the next configuration step

1. Physical board labels, component markings, wiring, and measured travel.
2. Current user confirmation of fitted parts and connection modes.
3. `PrinterConfigs/PrinterInfo/PartList.info` for recorded changes, then `AKSConfig` for the recent custom layout.
4. `GeminiAI` and `Siboor` as comparison material where the above sources do not settle a value.

No MCU identifier, pin assignment, motor current, temperature sensor type, or homing setting should be copied into a live printer configuration solely from a reference file.
