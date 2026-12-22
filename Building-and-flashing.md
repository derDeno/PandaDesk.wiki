# Install PandaDesk over USB

[Documentation](Home) · [PandaDesk](https://github.com/derDeno/PandaDesk)

Use the full image, named `pandadesk-v<version>-full.bin`, to install PandaDesk
over USB. Flashing the full image clears saved Wi-Fi, desk, and MQTT settings.

1. Look for the full image under **Assets** in [PandaDesk releases](https://github.com/derDeno/PandaDesk/releases).
   You can also use the full image from a [local firmware build](https://github.com/derDeno/PandaDesk/blob/dev/README.md#build-from-source).
2. Connect PandaDesk to your computer with a USB-C data cable.
3. With [esptool installed](https://docs.espressif.com/projects/esptool/en/latest/esp32c6/installation.html),
   open a terminal in the folder containing the image. Replace `COM3` with
   PandaDesk's serial port and replace `<version>` with the version in the filename.

   ```sh
   python -m esptool --chip esp32c6 --port COM3 write-flash 0x0 "pandadesk-v<version>-full.bin"
   ```

4. Wait for esptool to finish, then follow the [setup guide](Setup) to connect
   PandaDesk to Wi-Fi and configure your desk.

For routine firmware updates, use the [web interface](Web-UI#updates-restart-and-reset).
