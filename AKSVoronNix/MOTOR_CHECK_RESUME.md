# Motor checks paused for mechanical work

Latest session: 30 December 2026. The owner asked to pause, commit and push while checking pulley grub screws and belt tension. Do not send more motion until the owner reports ready and is watching.

## Results and next checks

| Motor | Observed result | Remaining work |
| --- | --- | --- |
| X and Y | UART and enable signals verified, but owner saw no physical movement during short individual tests | Check plugs, motor coils, motor power and mechanical drive before retesting |
| Z0, expected front-left | Owner confirmed first movement raised the corner during an earlier slow 2 mm test | Repeat shaft/pulley/belt inspection after mechanical work; latest 3 mm sequence did not retest Z0 |
| Z1, expected rear-left | Repeated 2 mm and then 3 mm commands; owner confirmed shaft turned while pulley and belt did not | Inspect and secure pulley grub screws; direction remains unconfirmed |
| Z2, expected rear-right | Slow 3 mm command, five-second hold and return completed without reported driver fault | Owner subsequently reported pulleys/belts need adjustment; individual corner direction and mechanical travel remain unconfirmed |
| Z3, expected front-right | Earlier small tests completed and owner reported all four Z motors moved | Not retested in the latest 3 mm sequence; direction remains unconfirmed |

The latest Z1 and Z2 tests used 0.5 mm/s and 2 mm/s² acceleration, TMC2209 at 0.8 A, and isolated manual-stepper diagnostics. No coordinated 10 mm or 20 mm gantry move was sent. A successful command or driver register read does not prove pulley, belt or gantry movement. Do not compensate for a loose pulley by changing direction or rotation distance.

Power off before touching pulley screws, belts, motor wiring or connectors. Check pulley attachment to shaft flats, belt engagement/tension and the complete drive path. After repairs, verify each corner's first positive move raises that corner, and that it returns, before any coordinated travel. Do not home while the required endstop/probe wiring is unavailable.

## State left on the Pi

- Klipper was restored to the normal Octopus-only maintenance `printer.cfg` and reported ready after the last Z2 test. The temporary motor diagnostic process was stopped.
- The normal profile defines no steppers or heaters. The diagnostic files are separate and are not included automatically.
- Burnt SB2240/SB0000 remain disconnected and excluded. The ordered EBB36 Gen 2 template remains disabled; UUID unknown. Cartographer remains excluded.
- Hotend PT1000 is monitored on Octopus T0/PF4; bed sensor is monitored on TB/PF3. No heating was performed.

## Power and USB observations

The owner reports converter power to Pi physical pins 2 (5 V) and 9 (GND), with the original DSI display powered from Pi physical pins 4 (5 V) and 6 (GND). The converter label states 5.2 V / 5 A / 25 W. Actual loaded voltage has not been measured or independently verified. Header power bypasses the Pi 3 micro-USB input fuse; polarity, wiring and suitable external protection need checking. Avoid simultaneous micro-USB power feeds.

Before the latest tests, five readings showed `throttled=0x50000`: historical undervoltage/throttling flags only, with no active flags. The flag remained `0x50000` at the recorded pre/post Z1 and Z2 checks. Earlier dips occurred during this boot, so this does not establish long-term power stability. The physical display image was not reconfirmed.

Earlier USB enumeration failures and a lost MCU connection interrupted testing. At the last successful test, Octopus USB-to-CAN and `can0` at 1 Mbit/s were working. Recheck USB, power flags and Klipper readiness when resuming rather than assuming they remain healthy.

Repository: `amitdumka/AKSVoron2.4`, branch `versionNext`. Read [MAINTENANCE_MODE.md](MAINTENANCE_MODE.md), [diagnostics/README.md](diagnostics/README.md) and [CAN_IDs.md](CAN_IDs.md) before continuing. SSH credentials are not stored in the repository.
