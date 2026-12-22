# Using the web UI

[Documentation](Home) · [PandaDesk](https://github.com/derDeno/PandaDesk)

Use a phone or computer on the same local network as PandaDesk. Open
`http://pandadesk.local/` or the board's IP address. For first-time Wi-Fi
and desk configuration, follow the [setup guide](Setup).

## Home: move the desk and use presets

- **Up / Down** moves the desk. Tap for a short move or hold to keep moving
  until you release the button.
- **Stop** ends movement, including a target-height move or preset recall.
- **Target height** moves to the height you enter within your saved limits.
- **Saved presets** recall a stored position or save the current desk height.
- **Lock desk / Unlock desk** controls the desk's child lock.

The available controls depend on your desk model and its reported capabilities.

## Updates, restart, and reset

1. Get the update file named `pandadesk-v<version>-ota.bin`. Look for it under
   **Assets** in [PandaDesk releases](https://github.com/derDeno/PandaDesk/releases).
   If the web interface shows **Update available**, it links to the release.
2. Open **Settings → Firmware update**. Choose the file under **OTA file** and
   select **Upload and install**.
3. Keep the device powered during the update and restart. Reopen the web
   interface and check the installed firmware version under **Info**.

The update installs the application and web interface together and keeps your
settings. Use the [USB installation guide](Building-and-flashing) for the full image.

**Restart device** reboots PandaDesk. **Reset device** clears the saved settings
after confirmation. Follow [setup](Setup) to reconnect and configure the desk.

## Info and device logs

Use **Info → Device information** to see the firmware version, network address,
and device status. Open **Logs** to see recent messages or use **Download logs**
to save them for troubleshooting.
