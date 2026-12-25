# AKS Voron host setup

These files assume Klipper, Moonraker, and KlipperScreen are installed on the same Raspberry Pi 3. A Mainsail or Fluidd browser interface can use the Pi's existing reverse proxy. Keep backups of the active config files, any saved Klipper calibration, and Moonraker database before merging.

| Repository file | Where it goes | Purpose |
| --- | --- | --- |
| [printer.cfg](printer.cfg) and `config/` | `~/printer_data/config/` | Klipper hardware, macros, and job services |
| [config/software/ui.cfg](config/software/ui.cfg) | Included by `printer.cfg` | G-code file folder, job progress, console responses, and object cancellation. File-print errors call the normal heater and print-fan cleanup macro. |
| [host/KlipperScreen.conf](host/KlipperScreen.conf) | `~/printer_data/config/KlipperScreen.conf` | Names the screen's printer connection **AKS Voron** and selects it as the default |
| [host/moonraker.conf](host/moonraker.conf) | `~/printer_data/config/moonraker.conf` | Baseline for a local Moonraker API, its Klipper socket, and print history |
| [host/aks-notifications.conf](host/aks-notifications.conf) | `~/printer_data/config/aks-notifications.conf` | Optional notifications for print completion and errors |

## Merge with the Pi configuration

1. Copy the Klipper files and make sure `~/printer_data/gcodes` exists and the services can access it. If the Pi already uses a different G-code directory, use that directory in `ui.cfg`. Keep one definition of `[virtual_sdcard]`, `[display_status]`, `[respond]`, `[exclude_object]`, and `[pause_resume]`. Stock Mainsail or Fluidd macro bundles can also define `PAUSE`, `RESUME`, and `CANCEL_PRINT`. Remove duplicate definitions or includes when adopting the AKS versions. [Mainsail config reference](https://github.com/mainsail-crew/docs/blob/zensical/docs/configuration/mainsail-cfg.md)
2. If KlipperScreen already has a `[printer Siboor]` section pointing to this same printer, rename that section to `[printer AKS Voron]` and set `default_printer: AKS Voron` in its existing `[main]` section. Preserve any other printer entries and screen settings. Restart KlipperScreen to pick up the name. The screen label is independent of the Pi's network hostname. [KlipperScreen configuration](https://klipperscreen.readthedocs.io/en/latest/Configuration/)
3. For an existing Moonraker installation, keep its active server, proxy, and authorization settings and merge only the entries you need. Check its Klipper socket matches the socket configured by the Klipper service. The example uses `{data_path}/comms/klippy.sock` on port 7125. The example binds to loopback for the local screen and proxy. Installations that connect directly from another device need their existing network bind address and access rules. Leave credentials on the Pi. [Moonraker configuration](https://moonraker.readthedocs.io/en/stable/configuration/)
4. For individual-object cancellation, have the slicer emit Klipper object definitions. Moonraker upload-time object processing is optional. The baseline leaves it at the default, which avoids the extra processing when the slicer already prepares the file. [Moonraker file manager](https://moonraker.readthedocs.io/en/stable/configuration/#file_manager)

## Print completion and error notifications

1. Choose a service that Moonraker's Apprise integration supports and obtain its destination URL. Keep it on the Pi in `~/printer_data/moonraker.secrets` under `[aks_notifications]` with the key `apprise_url`. Restrict read access to the Moonraker service account. Keep the secrets file out of Git. [Moonraker secrets and notifier setup](https://moonraker.readthedocs.io/en/stable/configuration/#notifiers)
2. Copy [aks-notifications.conf](host/aks-notifications.conf) next to the active `moonraker.conf` and uncomment `[include aks-notifications.conf]` in that file. If the active configuration already defines `[secrets]`, keep one definition when merging. After restarting Moonraker while the printer is idle, check its log for notifier configuration errors.
3. The notifier sends the **complete** or **error** state. It sends no webcam images or filenames. On a later print, use the Mainsail dashboard over Tailscale for details. The repository include stays commented out until a destination is selected.

## Checks before printing

- KlipperScreen lists **AKS Voron** and can reach Moonraker.
- Moonraker connects to Klipper and shows the configured G-code folder. Review the logs if either service reports an error.
- The Cartographer CAN UUID in [config/mcu/can.cfg](config/mcu/can.cfg) still needs the installed device's ID. Follow the [commissioning checks](SETUP.md#startup-and-hardware-checks-before-printing) before using printer movement or heating controls.
