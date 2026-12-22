# PandaDesk documentation

[PandaDesk overview](https://github.com/derDeno/PandaDesk)

**Firmware 2.0** embeds the web UI in the application and ships two files per release.
The full image is for [USB installation](Building-and-flashing#build-and-install-over-usb).
The app-only image is for [Web UI updates](Web-UI#updates-restart-and-reset).
Use USB to upgrade from 1.x or switch from a combined-image updater. Flashing
the full image clears saved settings. Record them first.

Start with [setup](Setup) if this is your first PandaDesk installation.

| Guide | What you will find |
| --- | --- |
| [Setup](Setup) | Wiring basics, first boot, Wi-Fi, desk configuration, and connection troubleshooting. |
| [Web UI](Web-UI) | Movement, target heights, presets, child lock, logs, LED status, updates, and reset. |
| [Stream Deck plugin](Stream-Deck-plugin) | Elgato Marketplace installation, board connection, actions, and troubleshooting. Marketplace link to be added. |
| [HTTP API](HTTP-API) | Request/response examples for state, capabilities, diagnostics, logs, and desk commands. |
| [Home Assistant / MQTT](Home-Assistant-and-MQTT) | Broker setup, discovery, and custom local integrations. |
| [Hardware and compatibility](Hardware-and-compatibility) | Interface targets, power, voltage limits, and wiring. |
| [Building and flashing](Building-and-flashing) | PlatformIO builds, USB installation, flash layout, migration, and protocol captures. |
| [Firmware architecture](Firmware-architecture) | Desk profiles, GPIO mapping, UART forwarding, wake handling, child lock, presets, scheduling, and checks. |

Commands in the technical guides run from the firmware root (the directory
containing `platformio.ini`), unless a guide says otherwise.
