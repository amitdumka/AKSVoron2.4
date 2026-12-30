# Historical Cartographer flashing transcript

For the latest paused commissioning session, see [MOTOR_CHECK_RESUME.md](MOTOR_CHECK_RESUME.md). Cartographer remains excluded from maintenance mode; this historical transcript is not the current resume procedure.

The following terminal note is retained as historical evidence. As verified on 29 December 2026, UUID `5af4f2cf6ba3` runs `CARTOGRAPHER 6.3.0` on CAN. Flashing is complete. Use [CAN_IDs.md](CAN_IDs.md) and [FIRMWARE_AND_RESUME.md](FIRMWARE_AND_RESUME.md) for current state and the next task.

This script can finish the job once the probe is on the CAN bus. To do it by hand
later (for example after a power cycle), run:

/home/pi/klippy-env/bin/python /home/pi/klipper/lib/katapult/flashtool.py -i can0 -f /home/pi/cartographer_firmware/firmware/v4/firmware/6.3.0/CartographerV4_6.3.0_CAN_1M_full_8kib_offset.bin -u 5af4f2cf6ba3

Then replace the probe's serial: line in your Klipper config with:

canbus_uuid: 5af4f2cf6ba3

-------------------------------------------------------------

Press Enter when the probe is connected via CAN to flash it now, or type q to finish by hand later:
