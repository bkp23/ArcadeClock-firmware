# ArcadeClock

A arcade-style clock with a Bambu printer status display.

### Cloud Mode Security Notice

When using Bambu Cloud, ArcadeClock connects through Bambu Lab's cloud MQTT service. Here is what you need to know:

- **No credentials are stored** - ArcadeClock never asks for your email or password. You extract an access token from your browser and paste it into the web interface.
- **Only the access token is stored** in the ESP32's flash memory. This token expires after about 3 months, at which point you simply paste a new one.
- **Read-only access** - ArcadeClock only reads printer status. It never sends commands or modifies printer settings.
- **Same approach as other community projects** - this is the same authentication method used by the [Home Assistant Bambu Lab integration](https://github.com/greghesp/ha-bambulab), [OctoPrint-Bambu](https://github.com/jneilliii/OctoPrint-BambuPrinter), and other trusted third-party tools.

## Updating an Existing Installation

### Automatic update

1. Open your ArcadeClock's IP address in your browser
2. Open **WiFi & System** and scroll to **Firmware Update**
3. On the **Auto Update** tab, click **Check for Updates**
4. If an update is available, click **Install on ArcadeClock**
5. Leave the page open and keep the device powered until it restarts

### Manual update

Use this if your browser can't reach GitHub, or to install a specific version.

1. Download the `_update.bin` file for your board from [Releases](https://github.com/bkp23/ArcadeClock-firmware/releases):
   - Most users will want the **ESP32-C3 Super Mini** version unless you know for sure you have a different board
2. Open your ArcadeClock's IP address in your browser
3. Open **WiFi & System** and scroll to **Firmware Update**
4. On the **Manual Upload** tab, choose the downloaded file and click **Upload & Update**

## Flashing a New Installation

1. Download the latest `_full.bin` from [Releases](https://github.com/bkp23/ArcadeClock-firmware/releases)
2. Open [ESP Web Flasher](https://espressif.github.io/esptool-js/) in Chrome or Edge
3. Connect your ESP32 via USB
4. Click **Connect** and select your device
5. Set flash address to **0x0**
6. Select the downloaded `.bin` file
7. Click **Program**

## Setup

### Configuration Guide

1. **Flash** the firmware (see above)
2. **Connect** to the `ArcadeClock-XXXX` WiFi network (password: `bambu1234`)
3. **Open** `192.168.4.1` in your browser
4. **Enter** your WiFi credentials and **Save** - the device restarts and connects to your WiFi
5. **Note the IP address** shown on the ESP32 display after it connects to WiFi
6. **Open** that IP address in your browser to access the full web interface

### Configure a Bambu printer (optional)

**LAN Direct** (P1P, P1S, X1, X1C, X1E, A1, A1 Mini):
- Printer IP address (found in printer Settings > Network)
- Serial number (see note below)
- LAN access code (8 characters, from printer Settings > Network)

**Bambu Cloud (All printers)**:
- Get your Bambu Cloud access token from your browser (see [Getting a Cloud Token](#getting-a-cloud-token) below)
- Paste the token into the web interface
- Enter your printer's serial number (see note below)

> **Important: Serial number is NOT the printer name.** The serial number is a 15-character code (for example `01P00A000000000`) found on the printer LCD under **Settings > Device > Serial Number**, or on the physical label on the back or bottom of the printer. Do not confuse it with the printer name shown in Bambu Studio (for example `3DP-01P-110`), which is a shortened version and will not work.

8. **Save Printer Settings** - the device connects to your printer

