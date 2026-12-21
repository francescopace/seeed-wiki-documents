---
description: Detect motion with Wi-Fi Channel State Information on a Seeed Studio XIAO ESP32 and send motion events to Home Assistant with ESPHome.
title: Deploying ESPectre on the Seeed Studio XIAO ESP32 series with ESPHome
keywords:
  - ESPectre
  - XIAO
  - ESPHome
  - WiFi
image: https://files.seeedstudio.com/wiki/XIAO_ESP32_Espectre/image1.webp
slug: /xiao-esp32--series-espresense
sku: 100010048,113991254,113991114, 113991054
last_update:
  date: 12/21/2026
  author: Francesco Pace
createdAt: '2026-01-26'
updatedAt: '2026-12-21'
url: https://wiki.seeedstudio.com/xiao-esp32--series-espresense/
---

# Deploying ESPectre on the Seeed Studio XIAO ESP32 series with ESPHome

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/XIAO_ESP32_Espectre/image1.png" alt="ESPectre on the Seeed Studio XIAO ESP32 series" style={{width:1000, height:'auto'}}/></div>

**Turn a [XIAO ESP32 board](https://www.seeedstudio.com/ESP32-Series-c-2580.html) into a motion sensor with ESPectre and ESPHome.** When someone moves in a room, the Wi-Fi signals traveling between the router and the XIAO change. It's like when you move your hand in front of a flashlight and see the shadow change. ESPectre measures these changes using Channel State Information (CSI) from the board's Wi-Fi connection.

Original guide by **Carla Guo**. XIAO configuration adapted from [ESPectre](https://espectre.dev/) by Francesco Pace.

## Features {#feature}

- **Wi-Fi motion detection.** Use the XIAO and your existing router. You don't need a camera, microphone, or wearable device.
- **Local processing.** The XIAO detects motion even when Home Assistant is offline. You can watch the readings in a terminal.
- **Home Assistant integration.** Trigger automations, adjust sensitivity, and recalibrate the sensor without reinstalling the firmware.

## What You Need

### Hardware

- A XIAO ESP32-C3, C5, C6, or S3 and a USB-C data cable. If your board requires an external antenna, attach it before powering the board.
- A 2.4 GHz Wi-Fi network with IPv4. For this example, the Wi-Fi gateway needs to respond to pings.

### Software {#software-all-free}

- [ESPHome 2026.12.0 or later](https://esphome.io/install/). Choose Device Builder for a graphical interface or the command-line tool to work in a terminal.
- Home Assistant on the same local network if you want to set up automations.

## Quick Start

**Upgrading an existing sensor?** Back up your YAML and secrets first. If you use Home Assistant, [update it to 2026.9.0 or later](https://esphome.io/blog/2026/12/16/esphome-2026-12/#upgrade-checklist) before installing the firmware. Earlier versions can recreate entities and remove associated helpers.

### 1. Install ESPHome

If you already have ESPHome 2026.12.0 or later, go to [step 2](#2-download-a-configuration-file). For a new installation, choose [ESPHome Device Builder](https://esphome.io/install/) in Home Assistant or on your computer, or follow the terminal instructions below. You only need one of these options.

<details>
<summary>Install the command-line tool in a Python virtual environment</summary>

Use Python 3.12 or later. Open a terminal in your project directory and run the commands for your operating system.

**macOS or Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "esphome>=2026.12.0"
```

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install "esphome>=2026.12.0"
```

Run `esphome version` to check the installation. If you open a new terminal, activate the environment again before running ESPHome commands.

</details>

### 2. Download a configuration file

<a href="/downloads/espectre-xiao.yaml" download="espectre-xiao.yaml">Download espectre-xiao.yaml</a>

This file covers all four boards and uses [ESPHome's built-in ESPectre component](https://esphome.io/components/espectre/). During the first build, ESPHome downloads a compatible SDK from the [Espressif Component Registry](https://components.espressif.com/components/francescopace/espectre).

In [Device Builder](https://esphome.io/install/getting-started/), create a device, choose **Import from File**, and select the downloaded YAML. Open **Edit**. If you use the command line, open the file in a text editor.

Set `xiao_board` under `substitutions` to match the model printed on your board. The example defaults to the C6.

| Board | Value for `xiao_board` | CPU (max.) | Wi-Fi | Onboard PSRAM |
| --- | --- | --- | --- | --- |
| [XIAO ESP32-C6](https://wiki.seeedstudio.com/xiao_esp32c6_getting_started/) | `seeed_xiao_esp32c6` | RISC-V, 160 MHz | Wi-Fi 6 | None |
| [XIAO ESP32-S3](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/) | `seeed_xiao_esp32s3` | Xtensa LX7, 240 MHz | Wi-Fi 4 | 8 MB |
| [XIAO ESP32-C3](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/) | `seeed_xiao_esp32c3` | RISC-V, 160 MHz | Wi-Fi 4 | None |
| [XIAO ESP32-C5](https://wiki.seeedstudio.com/xiao_esp32c5_getting_started/) | `seeed_xiao_esp32c5` | RISC-V, 240 MHz | Wi-Fi 6 | 8 MB |

The C5 also supports 5 GHz. For this walkthrough, use a 2.4 GHz network with any of the four boards. The example runs without PSRAM.

**Moving from the external component?** If your old YAML loads `espectre` under `external_components`, start with the downloaded file. Keep its top-level `espectre:` block and leave out the old Git source. To reuse your hostname, copy your previous `esphome.name`. Record any custom detection settings before flashing and check the [built-in component options](https://esphome.io/components/espectre/) before reapplying them.

### 3. Configure Wi-Fi and encryption {#4-configure-wifi}

Set the Wi-Fi credentials **before** installing the firmware. This example does not start a fallback access point. If you're setting up [several sensors](#single-or-multiple-sensors), give each board its own name and key now.

Open **Secrets** in Device Builder or create `secrets.yaml` beside `espectre-xiao.yaml` on your computer. Reuse existing Wi-Fi entries if they match your network. Add any missing entries and replace the placeholders.

```yaml
wifi_ssid: "Your Wi-Fi network name"
wifi_password: "Your Wi-Fi password"
xiao_api_key: "Your base64-encoded 32-byte key"
```

If the board already has an API encryption key, reuse it for `xiao_api_key`. If you need a new key, copy the one generated in your browser on [ESPHome's Native API page](https://esphome.io/components/api/) or run `openssl rand -base64 32` in a terminal. Paste the key between the quotes. It protects the Home Assistant connection and over-the-air updates. Keep `secrets.yaml` private.

### 4. Build and flash {#3-build-and-flash}

Connect the XIAO to your computer. In Device Builder, save the configuration, select **Install**, and follow the USB installation prompts. Select your XIAO's serial port.

If you use the command line, run these commands from the directory containing both YAML files. Select the USB serial port when prompted.

```bash
esphome config espectre-xiao.yaml
esphome run espectre-xiao.yaml --no-logs
```

The board connects to Wi-Fi using the credentials you supplied before installation. If it stays offline, check the network name and password in `secrets.yaml`, then install again over USB.

### 5. Place the Sensor

Start about 3–8 m from the access point. The best position depends on the layout of the room and where you want to detect movement.

> **Placement tips**
>
> - Try a desk or shelf about 1–1.5 m above the floor, near the path people walk. The XIAO can also pick up signals reflected by walls and furniture.
> - Secure the board and cable. Keep the antenna clear of metal cabinets, refrigerators, and other large obstacles.
> - Avoid enclosed spaces and corners far from the walking path. A nearby fan or a moving curtain can trigger the sensor.

Restart the XIAO in its final position. Keep the room still while the default Lightweight detector [calibrates](#automatic-subcarrier-selection). This usually takes about 10 seconds and can take up to 30 seconds if there is movement. **Motion** can be `unknown` during calibration. If it stays `unknown`, check that the board is connected to Wi-Fi and the gateway responds to pings.

For Home Assistant, continue to [step 6](#6-home-assistant-integration).

**To check readings in a terminal**, run this command from the directory containing both YAML files. Replace `espectre-xiao.local` with the board's IP address if you changed its name or local discovery fails.

```bash
esphome logs espectre-xiao.yaml --device espectre-xiao.local --states
```

Leave the terminal open while you [test motion detection in step 7](#7-configuration-parameters). Press **Ctrl+C** to exit when you're done.

### 6. Home Assistant Integration

1. In Home Assistant, open **Settings → Devices & services**.
2. Look for your XIAO under **Discovered**. Select **Add** or **Configure** on its ESPHome card. If the board does not appear, choose **Add integration → ESPHome** and enter its IP address and port `6053`.
3. When asked for the encryption key, paste the key you set for this board in step 3.
4. Open the device (**ESPectre XIAO** by default) and wait for **Calibrating** to turn off.

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/XIAO_ESP32_Espectre/image5.png" alt="Home Assistant Integrations page with the discovered ESPectre device highlighted" style={{width:1000, height:'auto'}}/></div>

*The original screenshot shows an ESPectre card with an Add button. The device name and button label may differ on your system.*

| Entity | Type | What it does |
| --- | --- | --- |
| **Motion** | Binary sensor | Turns on when the XIAO detects movement. Use it to trigger automations. |
| **Movement Score** | Sensor | Shows the detector's score from 0 to 1. |
| **Threshold** | Number | Sets the score above which a reading counts toward motion. |
| **Calibrating** | Binary sensor | Stays on while the detector calibrates. |
| **Recalibrate** | Button | Starts a new calibration. |

If you upgraded an existing sensor, check the entity IDs in your automations and dashboards.

### 7. Test and tune motion detection {#7-configuration-parameters}

Walk through the area you want to monitor. **Movement Score** should rise and **Motion** should turn on. Stand still and check that motion clears. Try the same test just outside the area to check for unwanted detections.

If the sensor misses movement, try another [sensor position](https://espectre.dev/guides/placement/) and restart the board.

In Home Assistant, open the device to adjust detection.

- Lower **Threshold** in small steps for missed movement. Raise it for false alarms. The range is 0–1. Manual changes last until the next calibration or restart.
- After rearranging furniture, press **Recalibrate** and keep the room still until **Calibrating** turns off.

## System Architecture

### Processing Pipeline

While connected to Wi-Fi, the XIAO pings the gateway. The replies let it measure how the signal changes as people move around the room.

```text
┌─────────────────┐
│    CSI Data     │  The XIAO measures the Wi-Fi channel.
└────────┬────────┘
         ▼
┌─────────────────┐
│   Lightweight   │  Calibration sets a threshold for the room.
│    detector     │  The detector calculates a movement score.
└────────┬────────┘
         ▼
┌─────────────────┐
│     Motion      │  Consecutive readings above or below the
│                 │  threshold turn the motion sensor on or off.
└────────┬────────┘
         ▼
┌─────────────────┐
│   ESPHome API   │  Read the results in Home Assistant or
│                 │  from the command line.
└─────────────────┘
```

### Single or Multiple Sensors

```
┌─────────┐  ┌─────────┐  ┌─────────┐
│ ESP32   │  │ ESP32   │  │ ESP32   │
│ Room 1  │  │ Room 2  │  │ Room 3  │
└────┬────┘  └────┬────┘  └────┬────┘
     │            │            │
     └────────────┴────────────┘
                  │
                  │ ESPHome Native API
                  ▼
         ┌────────────────────┐
         │   Home Assistant   │
         │   (Auto-discovery) │
         └────────────────────┘
```

For one room, start with a single XIAO. To cover several rooms, connect each board to Home Assistant and calibrate it in its final position.

Make a separate copy of the YAML for each board.

- Give each copy a unique `esphome.name`, such as `espectre-hall` or `espectre-office`. Set `friendly_name` to a label you can recognize in Home Assistant.
- Use a different API key for each board. If you share one `secrets.yaml`, give each key its own entry. For example, use `!secret hall_api_key` in the hallway copy and `!secret office_api_key` in the office copy.

### Automatic calibration {#automatic-subcarrier-selection}

A Wi-Fi channel contains many narrow frequency bands called subcarriers. The Lightweight detector samples a fixed set of subcarriers. During calibration, it measures how much the signal varies in a still room and uses that baseline to set the motion threshold.

## What You Can Do With It

- **Hallway lighting.** Turn on a light when **Motion** turns on. Switch it off after five minutes without movement.
- **Activity notifications.** Have Home Assistant send a notification when the sensor detects movement in your workshop while you're away.
- **Room activity.** Compare motion events from several rooms in the Home Assistant history view.

A person sitting still may stop triggering the sensor. Use motion events to start an automation and allow for pauses before switching anything off.

## Technical Deep Dive

- [ESPHome's ESPectre component](https://esphome.io/components/espectre/) explains traffic sources, detection algorithms, and the settings that control how quickly **Motion** turns on and off.
- [Home Assistant's ESPHome integration](https://www.home-assistant.io/integrations/esphome/) explains discovery and manual pairing.
- [Seeed Studio's XIAO ESP32 CSI reference project](https://github.com/Seeed-Studio/OSHW-XIAO-Series/tree/main/projects/reference-projects/XIAO_ESP32_CSI_Espectre) provides additional background. For this walkthrough, use the [YAML in step 2](#2-download-a-configuration-file).

## Tech Support & Product Discussion

Thank you for choosing our products! We are here to provide you with different support to ensure that your experience with our products is as smooth as possible. We offer several communication channels to cater to different preferences and needs.

<div class="button_tech_support_container">
<a href="https://forum.seeedstudio.com/" class="button_forum"></a>
<a href="https://www.seeedstudio.com/contacts" class="button_email"></a>
</div>

<div class="button_tech_support_container">
<a href="https://discord.gg/eWkprNDMU7" class="button_discord"></a>
<a href="https://github.com/Seeed-Studio/wiki-documents/discussions/69" class="button_discussion"></a>
</div>
