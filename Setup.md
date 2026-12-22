# Setup and network access

[Documentation](Home) · [PandaDesk](https://github.com/derDeno/PandaDesk)

**Firmware 2.x** · [View the 1.x guide](https://github.com/derDeno/PandaDesk/wiki/Setup/c0c5473731e5f6acc34e84497655a8168692ab36)

## Before you start

Check [hardware compatibility, wiring, and voltage limits](Hardware-and-compatibility) for your
exact controller/handset pair. Connect only one desk/interface pair at a time.
For inline operation, connect the handset to **IN** and the controller to **OUT**;
a supported accessory-port installation uses **OUT** only. PandaDesk must remain
powered for an inline handset to work. Use USB-C if desk power is unknown or insufficient.

Use the [full USB image](Building-and-flashing#build-and-install-over-usb) for new
boards, upgrades from 1.x, and switches from the combined-image updater. The
application includes the entire web UI.

## Connect to Wi-Fi

1. Power PandaDesk and join its open **PandaDesk-XXXX** Wi-Fi network.
2. Open the sign-in window or visit `http://192.168.4.1/`. Use a trusted
   location for setup. The temporary network is open and the portal uses HTTP.
3. Select **Scan for networks** and choose your 2.4 GHz network, or enter its
   name manually. Enter the password, leaving it blank for an open network.
   Choose **Connect and save**. PandaDesk checks the connection before writing
   the credentials and restarting. If it fails, check your details and retry.
4. Reconnect your phone or computer to the same local network as PandaDesk.
5. Open `http://pandadesk.local`. If that name is taken, use
   `http://pandadesk-xxxx.local` with your board's four-digit suffix, or find its
   IP address in your router's client list under **PandaDesk-XXXX**.

## Configure your desk

1. Open **Settings → Desk settings**.
2. Select the matching **Desk profile** and **Desk model**. Entries marked
   unqualified or not verified still need hardware validation; a connector or
   brand name alone does not prove compatibility.
3. Enter your desk's minimum and maximum heights in cm, with one decimal place.
4. Select **Save desk settings**, then **Restart device** to apply the profile.
5. Return to **Home**, wait for the desk controller to respond, and check its
   status before using the controls. Available actions depend on the selected
   profile and the controller data PandaDesk has received.

Continue with [using the web UI](Web-UI), the [Stream Deck plugin](Stream-Deck-plugin),
or [Home Assistant / MQTT](Home-Assistant-and-MQTT).

## Connection troubleshooting

- If the setup network returns, PandaDesk could not connect or reconnect to
  the saved Wi-Fi network. Check the network name, password, and router availability.
- If the `.local` address does not resolve, use the device IP address. The fallback
  name and DHCP name are automatic and appear under **Settings → Device settings**.
- If controls remain disabled, check the selected profile/model, restart after
  changing desk settings, and check desk power and cabling.
- If the sign-in window stays closed, stay connected to **PandaDesk-XXXX**
  even when warned about missing internet access. Open `http://192.168.4.1/`
  directly. If scanning is busy during a retry, enter the SSID manually.

## Setup access point and captive portal

The DHCP hostname is always `PandaDesk-XXXX`, using the final four uppercase
hexadecimal digits of the station MAC, exactly like the setup AP's SSID.
It is set before Wi-Fi connects, so DHCP servers/network controllers can learn
it from the first lease request. Home Assistant also uses this stable device name.

mDNS first checks and registers `pandadesk.local`. If the name is already in use,
it registers `pandadesk-xxxx.local`, with the same four MAC digits in lowercase.
The mDNS probe also handles simultaneous starts: if it detects a later collision,
the Wi-Fi task selects the MAC suffix. If even that fallback collides, mDNS stops
and logs the conflict; the web UI remains accessible by IP. DHCP and AP names
stay fixed throughout. The device settings UI displays both automatic names;
previously saved custom hostnames no longer override them.

After installing the firmware, reboot/reconnect to obtain a new DHCP lease and
check the reported hostname in UniFi. A controller's saved device alias or old
client entry may need to be updated separately; the firmware advertises its
hostname but cannot force the controller's display name.

Without saved Wi-Fi credentials, or when connecting/reconnecting times out,
PandaDesk opens the `PandaDesk-XXXX` setup network. DHCP advertises the AP itself
as DNS server. IPv4 lookups resolve to the AP address with a zero TTL.
Foreign hosts and connectivity checks such as Android `/generate_204` and
Windows `/connecttest.txt` redirect to the AP root. Apple probes receive HTML
with a refresh and a link. The dedicated setup page needs no internet access.

Only network scanning and Wi-Fi setup are available through the portal.
Normal desk controls and firmware updates return after joining the LAN.
During a fallback PandaDesk keeps retrying the saved network between setup
operations. On recovery it stops captive DNS and the AP automatically.

After connecting, clients with captive-portal detection enabled should open
the setup window or show a "Sign in to Wi-Fi" notification. Automatic opening
depends on the client's OS and settings; HTTPS requests cannot be redirected.
The serial log reports the portal URL and DNS startup failures.

Host checks (clang++, Python and Node.js required), from the firmware repository root:

```sh
clang++ -std=c++17 -Iinclude tests/captive_dns_test.cpp -o captive_dns_test.exe
./captive_dns_test.exe
python tests/check_hostname.py
python tests/check_wifi_reconnect.py
node tests/check_portal.js
```

Hardware check: forget the setup network on Android, iOS and Windows, reconnect,
and verify that the setup UI opens or is offered without entering an IP address.
Repeat after disconnecting the saved router to exercise AP fallback. Verify that
Wi-Fi settings can still be saved inside the captive window and that the device
then reboots into station mode.
