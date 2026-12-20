---
sidebar_position: 1
title: ESPectre WiFi CSI Human Motion Detection
description: Contactless human motion detection based on ESP32 and WiFi CSI
---

# ESPectre: Human Motion Detection Based on WiFi CSI

[ESPectre](https://github.com/francescopace/espectre) detects motion by measuring changes in Wi-Fi Channel State Information (CSI) while the ESP32 is connected to its access point. On the [NM-CYD-C5](/docs/products/nm-cyd-c5), the display shows motion and lets you adjust sensitivity without Home Assistant.

**[Install ESPectre 3.x on the NM-CYD-C5](./espectre-nm-cyd-c5-usage)**

## Features

| Feature | Description |
|---------|-------------|
| Contactless sensing | Uses Wi-Fi signals without cameras, microphones, or wearables. |
| Detection profiles | Choose Lightweight or High Accuracy in ESPectre 3.x. |
| Calibration | The default Lightweight profile sets a threshold at startup. |
| Integration | Use Home Assistant through ESPHome or connect to [Device settings](https://espectre.dev/tools/device-settings/). |
| Local controls | View the graph, adjust the threshold, and recalibrate on the touchscreen. |

## How It Works

As you move around a room, the signal paths between the access point and the board change. ESPectre measures those changes and reports two values.

- **Movement Score** ranges from 0 to 1 and describes the strength of the motion signal.
- **Motion Detected** turns on after consecutive readings above the threshold and clears after consecutive readings below it.

Try walking through the room, then standing still. A person who stays still can stop triggering motion.

## NM-CYD-C5 Adaptation

The [display example](./espectre-nm-cyd-c5) uses the 2.8-inch 320×240 display and XPT2046 touch panel. The header shows the board's IP address, the current motion state, and the selected profile. The graph highlights scores above the threshold in red.

Use the outer buttons to adjust the threshold in steps of 0.05. Tap **CALIBRATE** after changing the room layout and keep the room still while calibration runs.

## Resources

- [ESPectre board guide for the NM-CYD-C5](https://github.com/francescopace/espectre/blob/main/src/cpp/frontend/esphome/examples/NM-CYD-C5/USAGE-NM-CYD-C5.md)
- [RockBase IoT Web Flasher](https://flash.rockbaseiot.com) — check the firmware version before choosing a build.
- [NM-CYD-C5 hardware repository](https://github.com/RockBase-lab/NM-CYD-C5)
