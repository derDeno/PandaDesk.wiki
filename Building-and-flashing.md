# Building, flashing, and updating

[Documentation](Home) · [PandaDesk](https://github.com/derDeno/PandaDesk)

**Firmware 2.x** · [View the 1.x guide](https://github.com/derDeno/PandaDesk/wiki/Building-and-flashing/c0c5473731e5f6acc34e84497655a8168692ab36)

Run the commands below from the firmware root (the directory containing
`platformio.ini`). In the PandaDesk firmware repository, this is the repository root.
Install PlatformIO with ESP-IDF support before building.

## Build and install over USB

Use the ESP32-C6-WROOM-1-N8 board with 8 MiB flash. **New boards and 1.x
installations require USB.** Firmware 2 changes the partition table and has
no 1.x OTA migration path. Record your settings before flashing.

Download the [release image](https://github.com/derDeno/PandaDesk/releases).
Writing it at `0x0` overwrites saved settings, including Wi-Fi, desk and MQTT.
With esptool installed, substitute your version in the following command.

```sh
python -m esptool --chip esp32c6 write_flash 0x0 PandaDesk_firmware_v2.0.0.bin
```

Alternatively, build, check and upload from source using PlatformIO.

```sh
pio run -e pandadesk-c6
python tests/check_firmware.py
pio run -e pandadesk-c6 -t upload
```

PlatformIO writes the bootloader, partition table, initial OTA data and application
at their respective offsets. This direct upload leaves the NVS region alone.
For a clean start from 1.x, use the complete image above. Continue with
[first-time setup](Setup).

## Update an existing installation

For 2.x, use [Settings → Firmware update](Web-UI#updates-restart-and-reset).
Select the same `PandaDesk_firmware_v<version>.bin` used for USB, from the release
or from `.pio/build/pandadesk-c6/`. Keep power connected through the restart.
The raw `firmware.bin` is an intermediate build file and cannot be uploaded here.

## Flash layout and builds

The `pandadesk-c6` environment targets ESP32-C6-WROOM-1-N8 with 8 MB flash.
[`boards/pandadesk-c6.json`](https://github.com/derDeno/PandaDesk/blob/main/boards/pandadesk-c6.json),
[`sdkconfig.defaults`](https://github.com/derDeno/PandaDesk/blob/main/sdkconfig.defaults), and [`partitions.csv`](https://github.com/derDeno/PandaDesk/blob/main/partitions.csv) define
the board, flash size, and partition layout.

| Partition | Offset | Size |
|---|---:|---:|
| NVS | `0x9000` | 24 KiB |
| OTA metadata | `0xF000` | 8 KiB |
| PHY initialization | `0x11000` | 4 KiB |
| App / OTA slot 0 | `0x20000` | 3,904 KiB |
| App / OTA slot 1 | `0x3F0000` | 3,904 KiB |
| Coredump | `0x7C0000` | 256 KiB |

The final partition ends at `0x800000`. Each slot contains the complete
application, with the web UI, portal and favicon embedded. `tests/check_firmware.py`
verifies the flash layout, OTA payload, version and embedded assets in the final file.
After building, run `python tests/check_http.py` with clang++ installed to exercise
the OTA and portal handlers with simulated HTTP requests and flash writes.

## Protocol captures

For Jiecang protocol captures, build `pio run -e pandadesk-c6-trace` and upload
that environment, then use `pio device monitor -b 115200`. This diagnostic
build logs transmitted bytes as `JiecangTX`, raw received bytes as `JiecangRXRaw`,
and validated controller frames as `JiecangRX` over USB Serial/JTAG. Controller frames with more than four
parameter bytes are reported as unsupported and are not decoded. Record the
handset's lock/unlock actions alongside the capture before assigning any
meaning to undocumented messages. USB provides logs, not a command shell;
the existing movement commands use HTTP/MQTT. Restore the normal build after
capturing because serial logging can affect UART timing.

For an existing checkout with a generated `sdkconfig.pandadesk-c6`, select
8 MB flash using `pio run -e pandadesk-c6 -t menuconfig`; defaults only apply
to settings that are not already saved.
