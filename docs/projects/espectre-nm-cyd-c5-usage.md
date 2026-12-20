---
sidebar_position: 3
title: ESPectre × NM-CYD-C5 Usage Guide
description: Build the ESPectre 3.x touchscreen example, connect to Wi-Fi, and add the NM-CYD-C5 to Home Assistant.
---

# ESPectre × NM-CYD-C5 Usage Guide

Use the [NM-CYD-C5 example](https://github.com/francescopace/espectre/blob/3.2.3/src/cpp/frontend/esphome/examples/espectre-cyd-c5.yaml) to see motion and adjust sensitivity on the touchscreen. Home Assistant is optional. The standard ESP32-C5 firmware leaves the screen blank.

This guide uses **ESPectre 3.2.3**. If your screen shows `THR +0.5`, see [Earlier firmware](#earlier-firmware) below.

## Build and install the display firmware

Download the [ESPectre 3.2.3 source](https://github.com/francescopace/espectre/tree/3.2.3) using **Code → Download ZIP**, or check out that tag. Keep the whole directory together. The display example includes the C5 configuration, the ESPHome component, and the SDK from this checkout.

Follow the [CLI setup instructions](https://github.com/francescopace/espectre/blob/3.2.3/docs/CLI.md#local-build-prerequisites) to install the Python dependencies. In the repository root, next to the `espectre` command, save this file as **`rockbase-c5.yaml`**. It gives the five display entities names so ESPHome also exposes them to Home Assistant.

```yaml
packages:
  display_board: !include src/cpp/frontend/esphome/examples/espectre-cyd-c5.yaml

espectre:
  movement_sensor:
    name: Movement Score
  motion_sensor:
    name: Motion Detected
  threshold_number:
    name: Threshold
  calibration_active_sensor:
    name: Calibration Active
  recalibrate_button:
    name: Recalibrate
```

Connect the NM-CYD-C5 with a USB data cable. Run these commands from the same directory. On Windows, replace `./espectre` with `.\espectre.cmd`.

```bash
./espectre esphome config --chip c5 --config rockbase-c5.yaml
./espectre esphome build --chip c5 --config rockbase-c5.yaml
./espectre esphome flash --chip c5 --config rockbase-c5.yaml
```

For later updates, rebuild with the same configuration. To upload over Wi-Fi, add `--device` followed by the IP address on the screen to the flash command.

## First-Time Provisioning

1. If the screen shows `NO WIFI`, connect your phone or computer to **ESPectre Fallback**.
2. Open `http://192.168.4.1` if the setup page does not appear automatically.
3. Choose a 2.4 GHz network and enter the password. The ESP32-C5 also supports 5 GHz, but detection quality on that band has not been characterized.
4. Wait for the IP address to appear at the top left. Leave the room still while the default Lightweight profile calibrates.

You can also configure Wi-Fi over USB with Improv Serial. From the repository root, run `./espectre provision --chip c5 --frontend esphome --ssid MyNetwork` with your network name.

## Screen Operation

Walk across the room after calibration. Watch for `IDLE` to change to `MOTION`. The graph shows about 68 seconds of movement scores. Segments above the dashed yellow threshold turn red. The motion indicator uses consecutive readings, so a single red segment may leave the display on `IDLE`.

| Control | When to use it |
|---------|----------------|
| `THR +0.05` | Raise the threshold if the sensor reports motion in an empty room. |
| `THR -0.05` | Lower the threshold if the sensor misses movement. |
| `CALIBRATE` | Recalibrate after changing the room layout. Keep the room still until `CALIBRATING...` clears. |

The threshold ranges from 0 to 1. Manual changes take effect immediately and last until recalibration or restart. Restart the board after moving it to a new location.

## Adding to Home Assistant

1. Put the board and Home Assistant on the same network.
2. In **Settings → Devices & services**, look for the ESPHome device named `espectre-` followed by the last six digits of its MAC address. Select **Configure**.
3. If discovery fails, select **Add integration → ESPHome** and enter the IP address on the screen and port `6053`.

Use **Motion Detected** as an automation trigger. **Movement Score** and **Threshold** correspond to the graph and its dashed line. **Recalibrate** starts calibration, and **Calibration Active** reports its progress as on or off. **Detection Profile** selects Lightweight or High Accuracy. **WiFi Signal** shows the signal strength in dBm.

## Web tools

On the same trusted network, open [ESPectre Device settings](https://espectre.dev/tools/device-settings/) and enter the IP address on the display. This example uses Direct HTTP. Use ESPHome for firmware updates.

## Troubleshooting

| Symptom | Solution |
|---------|----------|
| The board connects, but the display is blank | Check that you built and flashed `rockbase-c5.yaml` with the display package. |
| The screen still shows `NO WIFI` | Check the network credentials and try USB provisioning. |
| Motion and threshold are missing in Home Assistant | Check the five names in `rockbase-c5.yaml`, then rebuild and upload that file. ESPHome keeps entities with only an ID internal. |
| The touch buttons are offset | Adjust the four values in `touchscreen.calibration` in the [display configuration](./espectre-nm-cyd-c5). |
| Motion readings are unstable | Check [sensor placement](https://espectre.dev/guides/placement/) and recalibrate with the room still. |

## Earlier firmware

Check the version when using the [RockBase IoT Web Flasher](https://flash.rockbaseiot.com). The pictures below show the earlier 2.x interface. Its threshold runs from 0 to 10 in steps of 0.5, and **Calibrate** is a switch. When upgrading, let 3.x calibrate again and update any automations that use the old switch or threshold values.

![Earlier display with 0.5 threshold steps](/img/applications/espectre/c5-espectre.png)

![Home Assistant entities on earlier firmware](/img/applications/espectre/esphome.png)
