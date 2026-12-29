# Raspberry Pi 3 buck converter voltage check

Keep the suspect SB2240 and SB0000 disconnected as recorded in [RESUME_AT_HOME.md](RESUME_AT_HOME.md). Use only accessible low-voltage DC points. Cover or isolate nearby mains terminals before powering the printer. If those terminals cannot be safely isolated, have a technician perform the measurements.

## Prepare the multimeter

1. Shut down the Pi and disconnect power before fitting clips or moving wiring.
2. Put the black lead in COM and the red lead in V/ohms. Select DC volts. Use auto range, or 20 V for the 5 V output and a range above 24 V for a 24 V input.
3. Check the module's printed IN+/IN- and OUT+/OUT- labels. Do not identify polarity from wire colour alone. Never use the A or mA jack, current mode, resistance or continuity mode across a live supply.
4. Use insulated miniature grabber clips or a keyed GPIO breakout. Attach them with power off, expose minimal metal, and prevent adjacent pins from touching. Power up only after checking the connections. [Fluke voltage measurement guide](https://www.fluke.com/en-us/learn/blog/digital-multimeters/how-to-measure-dc-voltage-with-a-digital-multimeter)

## Measurement points

| Measurement | Black probe | Red probe | Expected observation |
| --- | --- | --- | --- |
| Buck input | IN- | IN+ | Close to its supplying 12 V or 24 V rail and stable while the Pi boots |
| Buck output | OUT- | OUT+ | Close to the module's specified 5 V output, measured with the Pi connected |
| Pi supply rail | GPIO header physical pin 6, GND | GPIO header physical pin 2 or 4, 5 V | Close to the buck output, allowing for cable, connector and input-path losses |

Physical pin numbers refer to the 40-pin header and differ from BCM GPIO numbers. Identify pin 1 from a verified Pi 3 pinout and the board's square pin-1 pad. Pins 1 and 2 form the first pair, 3 and 4 the next, then 5 and 6. Pin 1 is 3.3 V. If the header is occupied or orientation is uncertain, use a labelled breakout or a technician instead of probing between bare pins. Measuring at pins 2/6 does not require powering through the header. [Raspberry Pi power and GPIO explanation](https://magazine.raspberrypi.com/articles/power-supply)

## Compare under load

Record buck input, buck output and Pi rail with the Pi at idle, then during boot and with the display and healthy USB camera operating. Move measurement clips only with power off. Use the meter's MIN/MAX function if available. A multimeter can miss brief dips and switching ripple.

- Output steady but Pi rail lower suggests loss in the output cable, connectors or Pi input path.
- Input steady but buck output falling suggests regulation, thermal, current-limit or module problems.
- Input and output both falling suggests a problem upstream of the buck.

For example, 5.00 V at OUT and 4.70 V at the Pi is a 0.30 V loss. Do not increase the converter voltage to compensate for a poor connection. Never feed 12 V or 24 V into the Pi. Treat the XY-3606 as a fixed-output module unless its actual documentation confirms adjustment is supported.

The official Pi micro-USB supply delivers 5.1 V at 2.5 A. Pi low-voltage detection is approximately 4.63 V, with tolerance. Aim for stable voltage near the intended 5 V supply level at the Pi, with margin above the warning threshold. [Official supply](https://www.raspberrypi.com/products/micro-usb-power-supply/) · [Raspberry Pi power warnings](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#power-supply-warnings)

## Wires and connectors

- Use the Pi 3 micro-USB power input with a short, good-quality cable. Prefer 18 AWG copper power conductors for the converter-to-Pi run, with a short purpose-made micro-USB power lead or appropriately rated connector assembly. Check actual conductor size rather than cable jacket thickness.
- Use properly crimped, current-rated locking connectors or sound terminal connections with strain relief. Avoid loose Dupont jumpers, breadboards, thin USB leads and multiple adapters for the power path. Keep both the 5 V and ground conductors short and substantial.
- Secure stranded wire in screw terminals with a correctly sized ferrule where appropriate. Check terminal torque and connector polarity. Fuse the converter feed appropriately for the wire and installation.
- Use a known-good official-style micro-USB supply as the comparison test, with the buck feed disconnected. Avoid parallel feeds from GPIO and micro-USB. GPIO powering bypasses input protection and requires a properly engineered protected supply path.

On the Pi, run `vcgencmd get_throttled` after a fresh boot and again under normal screen/camera load. `0x0` means no flags are set. `0x50005` means current undervoltage and throttling plus their historical flags. `0x50000` records previous undervoltage/throttling without those active bits. Persistent warnings need investigation even if a meter shows an acceptable average voltage. [Raspberry Pi diagnostic flags](https://www.raspberrypi.com/documentation/computers/os.html#get_throttled)

| Condition | Input V | Output V | Pi rail V | get_throttled |
| --- | --- | --- | --- | --- |
| Idle | | | | |
| Boot / MIN reading | | | | |
| Screen and camera | | | | |

These checks require no printer motion, heater tests or print job. A stable supply does not establish the cause of the damaged toolhead boards or repair the white display.
