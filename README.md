# ArcadeClock

A arcade-style clock with a Bambu printer status display.

## Updating an Existing Installation

### Automatic update via device

This is the ideal path for devices that have a working button and WiFi connection.

1. Unplug the USB cable from your ArcadeClock, then plug it back in
2. When the display shows **WiFi Connected**, hold the button until the boot menu appears.
3. Navigate the menu by tapping the button to change selection and holding it to select.

### Automatic update via browser

1. Open your ArcadeClock's IP address in your browser
2. Open the **Firmware Update** section
3. Click **Check for Updates** then **Install on ArcadeClock**

### Manual update via browser

Use this if your ArcadeClock can't reach GitHub, or to install a specific version.

1. Download the `_update.bin` file for your board from [Releases](https://github.com/bkp23/ArcadeClock-firmware/releases):
   - Most users will want the **ESP32-C3 Super Mini** version unless you know for sure you have a different board
2. Open your ArcadeClock's IP address in your browser
3. Open the **Firmware Update** section
4. On the **Manual Upload** tab, choose the downloaded file and click **Upload & Update**

## Flashing a New Installation

1. Download the latest `_full.bin` from [Releases](https://github.com/bkp23/ArcadeClock-firmware/releases)
2. Open [ESP Web Flasher](https://espressif.github.io/esptool-js/) in Chrome or Edge
3. Connect your ESP32 via USB
4. Click **Connect** and select your device
5. Set flash address to **0x0** and click **Program**

## Setup

### Configuration Guide

1. **Flash** the firmware (see above)
2. **Connect** to the `ArcadeClock-XXXX` WiFi network (password: `bambu1234`)
3. **Open** `192.168.4.1` in your browser
4. **Enter** your WiFi credentials and **Save** - the device restarts and connects to your WiFi
5. **Note the IP address** shown on the ESP32 display after it connects to WiFi
6. **Open** that IP address in your browser to access the full web interface

### Cloud Mode Security Notice

When using Bambu Cloud, ArcadeClock connects through Bambu Lab's cloud MQTT service. Here is what you need to know:

- **No credentials are stored** - ArcadeClock never asks for your email or password. You extract an access token from your browser and paste it into the web interface.
- **Only the access token is stored** in the ESP32's flash memory. This token expires after about 3 months, at which point you simply paste a new one.
- **Read-only access** - ArcadeClock only reads printer status. It never sends commands or modifies printer settings.
- **Same approach as other community projects** - this is the same authentication method used by the [Home Assistant Bambu Lab integration](https://github.com/greghesp/ha-bambulab), [OctoPrint-Bambu](https://github.com/jneilliii/OctoPrint-BambuPrinter), and other trusted third-party tools.

