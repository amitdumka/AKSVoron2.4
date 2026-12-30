# Resume at home

**Latest stop point:** Motor testing is paused for pulley attachment and belt work. Read [MOTOR_CHECK_RESUME.md](MOTOR_CHECK_RESUME.md) first. Z1's shaft turned without its pulley/belt; Z2 completed a separate slow test, but its physical direction is unconfirmed. No coordinated 20 mm move was sent. Maintenance mode was restored and ready.

**Update, 30 December 2026** — The owner ordered EBB36 Gen 2 CAN. [MAINTENANCE_MODE.md](MAINTENANCE_MODE.md) supersedes the previous sensor stop point. The PT1000 now responds on Octopus T0/PF4 at about 23.7 °C, approximately 1092 ohms. Klipper is ready in Octopus-only monitoring mode, with damaged and pending toolhead MCUs, Cartographer, heaters and motors not loaded.

Updated 29 December 2026. Start here before using the other commissioning notes.

## Current stop point

The owner reported that attaching SB0000 made the SB2240 LEDs go out, removing SB0000 initially restored the LEDs, and later ICs became excessively hot even with SB0000 removed. The exact failed components and cause have not been established. **Keep the damaged SB2240 and SB0000 disconnected from USB and printer power. Do not resume sensor or heater tests on those boards.** Have the supply, polarity, wiring and daughterboard checked before connecting a replacement.

The Raspberry Pi remains reachable at `192.168.11.73` on the printer's local network, hostname `AKSVoron`, user `pi`. That private address is not an Internet endpoint. From home, access requires being on the same network or having an independently verified remote-access connection. The Tailscale instructions in HOST_SETUP.md do not establish that it is installed or connected.

## Display fault remains unresolved

Use [POWER_CHECK.md](POWER_CHECK.md) for multimeter measurement points and Pi power wiring checks.

The original 7-inch Raspberry Pi DSI panel shows white. KlipperScreen runs and an X11 screenshot shows the normal interface at 800×480. Restarting KlipperScreen and cycling the DSI output did not restore the physical picture.

The Pi repeatedly reported active undervoltage, `throttled=0x50005`. Reducing backlight brightness from 255 to 128 temporarily cleared the active flags, but undervoltage returned and the panel stayed white. That brightness adjustment was temporary, with no persistent boot brightness change. The owner reports a 5 A buck converter; its current rating does not establish stable voltage at the Pi.

The next display check is the Pi and panel on a known-good recommended Pi 3 supply, with the buck feed disconnected and no damaged toolhead boards connected. Shut down and remove power before reseating the DSI ribbon at either end. If the panel stays white with verified stable power and a sound ribbon, investigate the display controller/panel. Do not assume that another software restart will repair it.

## Firmware work completed before the hardware fault

| Device | Verified CAN UUID | Last verified application |
| --- | --- | --- |
| Octopus V1 USB-to-CAN bridge | `9eebd89dce01` | Klipper `v0.14.0-20-g57330fa0` |
| SB2240, now suspect/damaged | `3ecfebf09431` | Klipper `v0.14.0-20-g57330fa0` |
| Cartographer V4 AIO | `5af4f2cf6ba3` | `CARTOGRAPHER 6.3.0` |

These are verified historical identities, not a claim that all devices currently respond. Later tests lost SB2240 and Cartographer communication, and the owner reported Cartographer's LED off. The CAN interface uses 1 Mbit/s. Keep the Octopus USB connection for the CAN bridge when testing healthy hardware.

Both controller updates were verified. SB2240 required USB DFU and an application at `0x08000000` with no bootloader offset. Readback matched the flashed binary. Exact layouts, hashes and backups are in [FIRMWARE_AND_RESUME.md](FIRMWARE_AND_RESUME.md), with USB recovery identities in [CAN_IDs.md](CAN_IDs.md).

## Sensor diagnosis before the hardware fault

The owner identified two wires in the middle of the four-pin RTD socket. The config was changed from direct PT1000 on PA3 to MAX31865 on PA4 / SPI1, nominal 1000 ohms, reference 4300 ohms, two wires. Selector positions should be 1 ON, 2 ON, 3 OFF, 4 ON. A later photo appeared to show those positions correctly, but sensor-only tests still reported `MAX31865 RTD input is disconnected`.

An alternative PT100 sensor-only diagnostic was attempted without modifying the normal PT1000 configuration. It was inconclusive because SB2240 stopped responding on CAN. No resistance measurement was supplied. No valid hotend temperature was established. No heating or motion tests were performed; the hotend heater was physically disconnected.

The current files retain the SB2240 pin map as a commissioning record. They are not a ready-to-deploy configuration for an EBB36 replacement. A new board requires its own verified pin map, CAN identity, sensor connection and commissioning.

## Replacement discussion

EBB36 Gen 2 was investigated for A4T. Community Gen 2 mounts exist for selected extruders, including WWG2; the exact mount for this printer's chosen extruder and carriage is still unconfirmed. No order or payment was placed by the assistant. Seller prices and stock must be checked again before purchase.

## Open this checkout on the home computer

Repository `https://github.com/amitdumka/AKSVoron2.4.git`, branch `versionNext`.

For a fresh checkout, run the following commands in the intended parent directory.

```powershell
git clone --branch versionNext https://github.com/amitdumka/AKSVoron2.4.git AKSVoron
Set-Location AKSVoron
```

For an existing clean checkout, check its status before switching and pulling.

```powershell
git status -sb
git switch versionNext
git pull --ff-only origin versionNext
```

Read this file first, then [CAN_IDs.md](CAN_IDs.md), [FIRMWARE_AND_RESUME.md](FIRMWARE_AND_RESUME.md), and [Specifications.md](Specifications.md). The original local firmware backups are on the current PC under `C:\Users\amitn\AKSVoron-backups`; they are not in Git. Copies on the Pi are listed in the firmware notes. No SSH password is committed.
