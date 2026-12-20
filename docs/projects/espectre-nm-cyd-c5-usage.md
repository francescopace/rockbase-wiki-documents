---
sidebar_position: 3
title: ESPectre × NM-CYD-C5 Usage Guide
description: Download the ESPHome configuration for the NM-CYD-C5 touchscreen, install it over USB, and connect to Wi-Fi.
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# ESPectre × NM-CYD-C5 Usage Guide

Use the NM-CYD-C5 touchscreen to see motion, adjust sensitivity, and recalibrate the sensor. The display works with or without Home Assistant.

If your screen shows `THR +0.5`, see [Earlier firmware](#earlier-firmware) below.

## Download and install

<a href={useBaseUrl('/downloads/espectre-cyd-c5.yaml')} download="espectre-cyd-c5.yaml">Download espectre-cyd-c5.yaml</a>

Use [ESPHome](https://esphome.io/install/) **2026.11.0 or later**. This file configures the display, touch panel, and Home Assistant entities. It uses the [built-in ESPectre component](https://esphome.io/components/espectre/) for motion detection. The standard installation needs no files from the ESPectre GitHub repository.

The first build needs internet access to download dependencies, including the ESPectre SDK from the ESP Component Registry and the Roboto font. Use a USB data cable for the first installation and a trusted local network for the board.

### ESPHome Device Builder

1. In Device Builder, create a device and choose **Import from File**.
2. Select `espectre-cyd-c5.yaml` and save the configuration. You will set up Wi-Fi after installation.
3. Connect the NM-CYD-C5 to your computer by USB. Choose **Install**, follow the USB installation prompts, and select the board's serial port.
4. Once the board starts, [connect it to Wi-Fi](#first-time-provisioning).

### ESPHome command line

If you prefer the command line, open a terminal in the folder containing the downloaded YAML. Connect the board by USB, run these commands, and select its serial port when prompted.

```bash
esphome config espectre-cyd-c5.yaml
esphome run espectre-cyd-c5.yaml --no-logs
```

Keep the YAML for future updates. Once the board is on Wi-Fi, you can install wirelessly in Device Builder or add `--device` followed by the IP address on the screen to the `esphome run` command.

## First-Time Provisioning

1. If the screen shows `NO WIFI`, connect your phone or computer to **ESPectre Fallback**.
2. Open `http://192.168.4.1` if the setup page does not appear automatically.
3. Choose a 2.4 GHz network and enter the password. The ESP32-C5 also supports 5 GHz, but detection quality on that band has not been characterized.
4. Wait for the IP address to appear at the top left. Leave the room still while the default Lightweight profile calibrates.

You can also set up Wi-Fi over USB using Improv Serial in [ESPHome Web](https://web.esphome.io/).

## Screen Operation

Walk across the room after calibration. Watch for `IDLE` to change to `MOTION`. The graph shows about 68 seconds of movement scores. Segments above the dashed yellow threshold turn red. The motion indicator uses consecutive readings, so a single red segment may leave the display on `IDLE`.

| Control | When to use it |
|---------|----------------|
| `THR +0.05` | Raise the threshold if the sensor reports motion in an empty room. |
| `THR -0.05` | Lower the threshold if the sensor misses movement. |
| `CALIBRATE` | Recalibrate after changing the room layout. Keep the room still until `CALIBRATING...` clears. |

The threshold ranges from 0 to 1. Manual changes take effect immediately. Recalibrating, changing the detection profile, or restarting the board resets the threshold. Restart the board after moving it to a new location.

## Adding to Home Assistant

1. Put the board and Home Assistant on the same network.
2. In **Settings → Devices & services**, look for the ESPHome device named `espectre-` followed by the last six digits of its MAC address. Select **Configure**.
3. If discovery fails, select **Add integration → ESPHome** and enter the IP address on the screen and port `6053`.

Use **Motion Detected** as an automation trigger. **Movement Score** and **Threshold** correspond to the graph and its dashed line. **Recalibrate** starts calibration, and **Calibration Active** reports its progress as on or off. **Detection Profile** selects Lightweight or High Accuracy. **WiFi Signal** shows the signal strength in dBm.

## Optional Direct HTTP

Direct HTTP is off by default. You can use the touchscreen, set up Wi-Fi, and connect to Home Assistant without it.

To use [ESPectre Device settings](https://espectre.dev/tools/device-settings/) or the ESPectre CLI over HTTP, append both blocks below at the end of the downloaded YAML. Keep the existing `espectre:` section. Only this option fetches the Direct add-on and its matching SDK from the ESPectre GitHub repository.

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/francescopace/espectre
      ref: "3.2.3"
      path: src/cpp/frontend/esphome/components
    components: [espectre_direct]
    refresh: never

espectre_direct:
```

Validate and reinstall the configuration with ESPHome. During code generation, ESPHome may report that the SDK version was `replaced by None`. This happens when it switches from a registry version to the SDK directory bundled with the add-on.

On the same trusted network, open Device settings and enter the IP address shown on the display. To turn Direct HTTP off again, remove both blocks and reinstall.

## Troubleshooting

| Symptom | Solution |
|---------|----------|
| The board connects, but the display is blank | The generic ESP32-C5 image lacks display support. Install the [NM-CYD-C5 configuration](#download-and-install) over USB. |
| The screen still shows `NO WIFI` | Check the network credentials and try USB provisioning. |
| The touchscreen works, but motion and threshold are missing in Home Assistant | Check that you installed [the YAML from this guide](#download-and-install). It declares the sensor and control entities that ESPHome exposes to Home Assistant. |
| The touch buttons are offset | Adjust the four values in `touchscreen.calibration` in the [display configuration](./espectre-nm-cyd-c5). |
| Motion readings are unstable | Check [sensor placement](https://espectre.dev/guides/placement/) and recalibrate with the room still. |

## Earlier firmware

Check the version when using the [RockBase IoT Web Flasher](https://flash.rockbaseiot.com). The pictures below show the earlier 2.x interface. Its threshold runs from 0 to 10 in steps of 0.5, and **Calibrate** is a switch. When upgrading, let 3.x calibrate again and update any automations that use the old switch or threshold values.

![Earlier display with 0.5 threshold steps](/img/applications/espectre/c5-espectre.png)

![Home Assistant entities on earlier firmware](/img/applications/espectre/esphome.png)
