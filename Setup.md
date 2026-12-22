# Set up PandaDesk

[Documentation](Home) · [PandaDesk](https://github.com/derDeno/PandaDesk)

## Before you start

- Check your exact desk controller and handset, wiring, and voltage limits in
  the [hardware and compatibility guide](Hardware-and-compatibility).
- Connect one desk/interface pair. For inline setups, connect the handset to
  **IN** and the controller to **OUT**. An accessory-port setup uses **OUT** only.
  PandaDesk needs power to forward handset commands in an inline setup.
- If the board needs firmware, follow the [USB installation guide](Building-and-flashing).

## Connect to Wi-Fi

1. Power PandaDesk and join its temporary **PandaDesk-XXXX** Wi-Fi network. Set up
   the board in a trusted location because this network is open.
2. Open the Wi-Fi sign-in page or enter `http://192.168.4.1/` in a browser.
3. Select **Scan for networks** or enter the name of your 2.4 GHz network.
   Enter its password and choose **Connect and save**. PandaDesk checks the
   connection, saves the settings, and restarts.
4. Rejoin your local Wi-Fi network and open `http://pandadesk.local/`.

## Configure your desk

1. Open **Settings → Desk settings**.
2. Select your **Desk profile** and **Desk model**.
3. Enter your desk's minimum and maximum heights in centimeters.
4. Choose **Save desk settings**, then **Restart device**.
5. Open **Home** and check that PandaDesk shows the desk status before using the
   [controls](Web-UI#home-move-the-desk-and-use-presets).

## Connection troubleshooting

- **The sign-in page did not open.** Stay connected to **PandaDesk-XXXX** even
  if your device reports no internet connection. Open `http://192.168.4.1/` directly.
- **The setup network reappeared.** Check your Wi-Fi name, password, and router, then retry.
- **`pandadesk.local` does not open.** Confirm your phone or computer is on the
  same network. Find **PandaDesk-XXXX** in your router's device list and open
  its IP address in your browser.
- **The desk controls are disabled.** Check power and cabling and confirm that
  you saved the correct desk profile and restarted PandaDesk.
