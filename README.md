We built a Printer!

https://www.patreon.com/The100/posts

Sources:
- https://github.com/MSzturc/the100/tree/main
- https://theforgetful.dev/the100/1.1/overview/intro/
- https://github.com/cpxazn/klipper_config/tree/main/

What makes ours unique
- Added a few mods
  - Power Switch [Printables link](https://www.printables.com/model/600340-c14-socketfused-switch-mount-for-the-100)
  - Split Cable Guides [Printables link](https://www.printables.com/model/538043-split-cable-guide-organizer-for-the-100-v11)
  - Reversed Screw Belt Fastener
  - Klicky Probe [Printables link](https://www.printables.com/model/694623-pcb-klicky-mounts-for-the100-v11)
- Refactored klipper config
  - Split theforgetfuldev's configuration into sections, like [cpxazn](https://github.com/cpxazn/klipper_config/tree/main/backups/fluidd-100)
  - Imported cpxazn's macros, modified a bit for my printer [cpxazn's macros](https://github.com/cpxazn/klipper_config/tree/main/macros)
    - No shell commands
    - Remove references to shell commands
- It's Ours
  - [9:28 SpeedBenchy](https://youtu.be/UMW2OY5mJ3A)

## Hardware

| Part | Details |
|---|---|
| Host | Banana Pi (user `klipper`, config in `/home/klipper/printer_data/config`) |
| Controller | BTT SKR Pico (RP2040), connected to the host by UART on `/dev/ttyS3` |
| Drivers | TMC2209 over UART (`gpio8`/`gpio9`): X = 0, Z = 1, Y = 2, E = 3. X and Y home sensorless |
| Probe | Klicky on `gpio29`, dock at the back-left (`dockmove_x`/`dockmove_y` in `user_variables.cfg`) |
| Multi-material | Mosaic Palette 2 on USB (`palette2.cfg`) |
| Accelerometer | ADXL345 on a separate RP2040 Pico, only for input-shaper tuning (commented out in `input_shaper.cfg`) |
| Web UI | Fluidd, with Fluidd's standard macros (`fluidd.cfg`) |

## File layout

- `printer.cfg`: includes everything, plus the MCU, fans and temperature sensors. Klipper writes tuned values (PID, mesh, probe Z offset, skew) to the `SAVE_CONFIG` block at the bottom. Don't set those values in other files, or `SAVE_CONFIG` will refuse to save.
- `kinematics.cfg`, `extruder.cfg`, `bed.cfg`, `probe.cfg`, `input_shaper.cfg`, `palette2.cfg`: hardware settings. `probe.cfg` also holds the Klicky attach and dock macros.
- `macros/`: print start/end, homing, bed mesh, filament and power macros.
- `user_variables.cfg`: settings you edit. It holds `_User_Variables` (Klicky positions and speeds, how often to re-mesh) and `_CLIENT_VARIABLE` (Fluidd's pause, resume and cancel settings).
- `fluidd.cfg`: a link to `~/fluidd-config/client.cfg`. Don't edit it; change `_CLIENT_VARIABLE` instead.
- Not in Git: `variables.cfg` (live state written by Klipper, such as `probe_attached`), backups, logs and secrets. See `.gitignore`.

## Slicer start and end G-code

`START_PRINT` homes the printer if needed, so the start G-code is one line:

```
START_PRINT HOTEND=[first_layer_temperature] BED=[first_layer_bed_temperature] PROBE=1
```

```
END_PRINT
```

`START_PRINT` options:
- `PROBE=1` probes an adaptive bed mesh covering only the printed objects (plus `adaptive_margin`). It is not saved. `PROBE=0` uses the saved `default` mesh, or none if there isn't one.
- A purge line is drawn along the left edge by default; `PURGE=0` skips it. `START_X=` sets where it starts (default 5) and `PRIME_DEPTH=` how far back it runs.

Bed mesh temperature:
- From `START_PRINT`, the mesh runs at the first-layer bed temperature (`BED=`).
- From the screen or console, `BED_MESH_CALIBRATE` heats the bed to at least `mesh_min_bed_temp` (55 °C, in `user_variables.cfg`) and puts the previous target back afterwards. `BED_MESH_CALIBRATE BED_TEMP=60` meshes at an exact temperature.

Adaptive meshing needs object labels in the G-code:
- PrusaSlicer: Print Settings → Output options → Label objects: **Firmware-specific**, with G-code flavor set to Klipper.
- OrcaSlicer: Process → Others → **Exclude objects** turned on.

Without labels, `PROBE=1` falls back to probing the whole bed. To refresh the saved `default` mesh, run `BED_MESH_CALIBRATE` and then `SAVE_CONFIG`.

The placeholder names above are PrusaSlicer/OrcaSlicer style; adjust them for your slicer.

## Rebuilding from scratch

1. **Host:** Armbian on the Banana Pi. Install Klipper, Moonraker, Fluidd and fluidd-config, for example with [KIAUH](https://github.com/dw-0/kiauh). The SKR Pico connects over a hardware UART, which shows up as `/dev/ttyS3`.
   - The UART is enabled with a device-tree overlay in `/boot/armbianEnv.txt` (Allwinner H3):
     ```
     overlay_prefix=sun8i-h3
     overlays=uart3
     ```
     Reboot after changing it. `armbian-config` can set the same thing.
   - `/dev/ttyS3` belongs to the `dialout` group, so the user `klipper` must be in it: `sudo usermod -aG dialout klipper`, then log out and back in.
2. **Config:** clone this repo so that `printer_data/config` lands in `/home/klipper/printer_data/config`. Check that `fluidd.cfg` still links to `~/fluidd-config/client.cfg`.
3. **Probe state:** dock the Klicky probe by hand, then create `variables.cfg`:
   ```
   [Variables]
   probe_attached = 0
   ```
4. **Firmware:** build Klipper for the SKR Pico from the saved settings in [`firmware/skr-pico.config`](firmware/skr-pico.config). They are: RP2040, no bootloader (flash starts at 0x100), serial on UART0 GPIO0/GPIO1 at 250000 baud.
   - Saved from Klipper v0.14.0. If you build a newer Klipper, `make olddefconfig` updates the options; check the version with `git -C ~/klipper describe --tags`.
   ```bash
   cp ~/printer_data/firmware/skr-pico.config ~/klipper/.config
   cd ~/klipper && make olddefconfig && make clean && make
   ```
   - Adjust the first path to wherever this repo is cloned.
   - `make olddefconfig` fills in any options added by newer Klipper versions.
   - Flash it: hold the BOOT button, connect USB, and copy `out/klipper.uf2` to the board.
   - After changing settings with `make menuconfig`, copy `~/klipper/.config` back into this repo.
5. **Check:** restart Klipper. Home, check the probe Z offset (`PROBE_CALIBRATE`), and re-run PID tuning if the heater or thermistor changed.
