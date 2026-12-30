# AKS Voron host setup

**Current host configuration** — The active [maintenance profile](MAINTENANCE_MODE.md) exposes read-only `hotend_t0` and `bed_monitor` temperatures. The screen template displays these sensors and hides unavailable toolhead controls. Printing and heater control are disabled until the replacement is commissioned.

**Current stop point** — Read [RESUME_AT_HOME.md](RESUME_AT_HOME.md) before hardware work. The SB2240/SB0000 assembly is suspected damaged and must remain unpowered. The Pi display remains white with recurring undervoltage. Firmware and identity records below describe previously verified devices.

These files assume Klipper, Moonraker, and KlipperScreen are installed on the same Raspberry Pi 3. A Mainsail or Fluidd browser interface can use the Pi's existing reverse proxy. Keep backups of the active config files, any saved Klipper calibration, and Moonraker database before merging.

| Repository file | Where it goes | Purpose |
| --- | --- | --- |
| [printer.cfg](printer.cfg) and `config/` | `~/printer_data/config/` | Klipper hardware, macros, and job services |
| [config/software/ui.cfg](config/software/ui.cfg) | Included by `printer.cfg` | G-code file folder, job progress, console responses, and object cancellation. File-print errors call the normal heater and print-fan cleanup macro. |
| [host/KlipperScreen.conf](host/KlipperScreen.conf) | `~/printer_data/config/KlipperScreen.conf` | Names the screen's printer connection **AKS Voron** and selects it as the default |
| [host/moonraker.conf](host/moonraker.conf) | `~/printer_data/config/moonraker.conf` | Baseline for a local Moonraker API, its Klipper socket, and print history |
| [host/crowsnest.conf](host/crowsnest.conf) | Merge into `~/printer_data/config/crowsnest.conf` | USB Logitech C270 video for Mainsail through the Pi's web proxy |
| [host/aks-timelapse.conf](host/aks-timelapse.conf) | `~/printer_data/config/aks-timelapse.conf` | Optional Moonraker Timelapse include for 30-second Hyperlapse with toolhead parking off |
| [host/aks-notifications.conf](host/aks-notifications.conf) | `~/printer_data/config/aks-notifications.conf` | Optional notifications for print completion and errors |

## Merge with the Pi configuration

1. Copy the Klipper files and make sure `~/printer_data/gcodes` exists and the services can access it. If the Pi already uses a different G-code directory, use that directory in `ui.cfg`. Keep one definition of `[virtual_sdcard]`, `[display_status]`, `[respond]`, `[exclude_object]`, and `[pause_resume]`. Stock Mainsail or Fluidd macro bundles can also define `PAUSE`, `RESUME`, and `CANCEL_PRINT`. Remove duplicate definitions or includes when adopting the AKS versions. [Mainsail config reference](https://github.com/mainsail-crew/docs/blob/zensical/docs/configuration/mainsail-cfg.md)
2. If KlipperScreen already has a `[printer Siboor]` section pointing to this same printer, rename that section to `[printer AKS Voron]` and set `default_printer: AKS Voron` in its existing `[main]` section. Preserve any other printer entries and screen settings. Restart KlipperScreen to pick up the name. The screen label is independent of the Pi's network hostname. [KlipperScreen configuration](https://klipperscreen.readthedocs.io/en/latest/Configuration/)
3. For an existing Moonraker installation, keep its active server, proxy, and authorization settings and merge only the entries you need. Check its Klipper socket matches the socket configured by the Klipper service. The example uses `{data_path}/comms/klippy.sock` on port 7125. The example binds to loopback for the local screen and proxy. Installations that connect directly from another device need their existing network bind address and access rules. Leave credentials on the Pi. [Moonraker configuration](https://moonraker.readthedocs.io/en/stable/configuration/)
4. For individual-object cancellation, have the slicer emit Klipper object definitions. Moonraker upload-time object processing is optional. The baseline leaves it at the default, which avoids the extra processing when the slicer already prepares the file. [Moonraker file manager](https://moonraker.readthedocs.io/en/stable/configuration/#file_manager)

## Logitech C270 live video

1. Plug the C270 into a USB port on the Pi. Check whether Crowsnest is already installed. If needed, install it using its [installation guide](https://docs.mainsail.xyz/crowsnest/setup/installation/).
2. Run `lsusb` and `ls -l /dev/v4l/by-id/` on the Pi. Replace the template's `REPLACE_WITH_C270_VIDEO_INDEX0` path with the actual Logitech capture device, usually the entry ending in `video-index0`. Crowsnest also lists devices and formats in its log. [Crowsnest camera settings](https://docs.mainsail.xyz/crowsnest/configuration/cam-section/)
3. Merge `[cam Logitech_C270]` into the Pi's active Crowsnest config. If this camera already has a section on port 8080, update that section instead of assigning the same port twice. Keep the installer-specific global settings, with `no_proxy: false` so the streamer stays behind the web proxy. Restart Crowsnest with `sudo systemctl restart crowsnest`. The starting profile is MJPEG at 640×480 and 10 fps. [Crowsnest global settings](https://docs.mainsail.xyz/crowsnest/configuration/crowsnest-section/)
4. From the local network, open Mainsail and add **AKS Voron Camera** in **Settings → Webcams**. With the standard Mainsail proxy on this Pi, choose MJPEG and set the relative stream URL to `/webcam/?action=stream` and the snapshot URL to `/webcam/?action=snapshot`. Use the existing Mainsail address to check the picture. [Mainsail webcam settings](https://docs.mainsail.xyz/settings/webcams/)

## Private remote access with Tailscale

1. Verify the Mainsail dashboard and C270 feed work on the local network first. Install Tailscale on the Pi using its Raspberry Pi OS instructions, then run `sudo tailscale up` on the Pi. Complete sign-in in your browser. [Tailscale Linux installation](https://tailscale.com/docs/install/linux)
2. Install Tailscale on your phone or laptop and sign it into the same Tailscale network, called a tailnet. Run `tailscale ip --4` on the Pi to find its Tailscale IPv4 address. Open `http://100.x.y.z` on the other device, substituting the Pi's actual address. Use the Mainsail web proxy's port if it differs from the default. The relative webcam URLs use the same address as the dashboard. [Tailscale IP addresses](https://tailscale.com/docs/concepts/ip-and-dns-addresses?tab=linux)
3. Test from your phone with Wi-Fi off and Tailscale connected. Confirm the dashboard and live video load while the printer is idle. Keep the existing Moonraker access rules and use its login if prompted. Restrict dashboard access to your authorized tailnet users and devices. Router port forwarding is unnecessary. Keep Moonraker, SSH, and the raw camera port off the public internet. [Mainsail remote access](https://docs.mainsail.xyz/faq/remote-access/)

If the dashboard loads and the video does not, open `/webcam/?action=snapshot` through the same Mainsail address. If that also fails locally, check `sudo journalctl -u crowsnest -n 50 --no-pager`, the selected camera device, and the web proxy's `/webcam/` route before changing Tailscale settings.

## Automatic print timelapse

1. Get the C270 stream working first. On the Pi, verify the local snapshot with `curl -fsS 'http://127.0.0.1:8080/?action=snapshot' -o /tmp/aks-voron-snapshot.jpg`. This is the same endpoint the timelapse service uses. No print is needed to check it.
2. Install Moonraker Timelapse on the Pi and verify `ffmpeg -version` works there. The plugin supplies `timelapse.cfg` for Klipper. Once that file is in the active config directory, enable `[include timelapse.cfg]` in the Pi's `printer.cfg` once. [Moonraker Timelapse installation](https://github.com/mainsail-crew/moonraker-timelapse/blob/main/docs/installation.md)
3. Copy [aks-timelapse.conf](host/aks-timelapse.conf) beside the Pi's active `moonraker.conf`. Enable `[include aks-timelapse.conf]` in the active Moonraker file. If the installer already added a `[timelapse]` section, merge any paths you want to preserve and keep one effective section. Restart Klipper and Moonraker while the printer is idle, then check **Mainsail → Settings → Timelapse**. Values set in the file can appear locked in Mainsail. [Timelapse settings](https://docs.mainsail.xyz/settings/timelapse/)

This profile takes one frame every **30 seconds** during a print and automatically renders the video after a completed job. **Park Toolhead is off**, so capture adds no parking moves. Hyperlapse requires no layer-change commands in the slicer. If the C270 uses a different Crowsnest port, update `snapshoturl` to match. [Moonraker Timelapse configuration](https://github.com/mainsail-crew/moonraker-timelapse/blob/main/docs/configuration.md)

## Print completion and error notifications

1. Choose a service that Moonraker's Apprise integration supports and obtain its destination URL. Keep it on the Pi in `~/printer_data/moonraker.secrets` under `[aks_notifications]` with the key `apprise_url`. Restrict read access to the Moonraker service account. Keep the secrets file out of Git. [Moonraker secrets and notifier setup](https://moonraker.readthedocs.io/en/stable/configuration/#notifiers)
2. Copy [aks-notifications.conf](host/aks-notifications.conf) next to the active `moonraker.conf` and uncomment `[include aks-notifications.conf]` in that file. If the active configuration already defines `[secrets]`, keep one definition when merging. After restarting Moonraker while the printer is idle, check its log for notifier configuration errors.
3. The notifier sends the **complete** or **error** state. It sends no webcam images or filenames. On a later print, use the Mainsail dashboard over Tailscale for details. The repository include stays commented out until a destination is selected.

## Checks before printing

- KlipperScreen lists **AKS Voron** and can reach Moonraker.
- Moonraker connects to Klipper and shows the configured G-code folder. Review the logs if either service reports an error.
- All three MCU application connections were verified on CAN at 1 Mbit/s. The former Cartographer USB path is historical. Klipper currently shuts down on the extruder temperature input. Resume with [FIRMWARE_AND_RESUME.md](FIRMWARE_AND_RESUME.md), then complete the [commissioning checks](SETUP.md#startup-and-hardware-checks-before-printing).
- Automatic nozzle wiping still needs the installed brush coordinates. Remote access and video checks require no printer motion, heating, or print job.

## AKS touchscreen controls and updates

Merge [aks-updates.conf](host/aks-updates.conf) through an include in the active Moonraker configuration to manage KlipperScreen, Crowsnest, timelapse, Cartographer and Mainsail updates. The Cartographer firmware repository update downloads firmware files and does not flash a device.

The KlipperScreen template adds an AKS Voron menu for macros, console, endstops, homing and leveling, parking, filament, fans, lights and input shaping. The macro panel provides parameter fields, including filament length. The print menu also links to the macro panel. These controls require Klipper to be ready, with the controllers connected and the printer commissioned.
