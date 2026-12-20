---
sidebar_position: 2
title: ESPectre Implementation on NM-CYD-C5
description: ESPectre display, touch, and ESPHome integration for the NM-CYD-C5
---

# ESPectre Implementation on NM-CYD-C5

The [NM-CYD-C5 configuration](./espectre-nm-cyd-c5-usage#download-and-install) combines the ESP32-C5 settings, display driver, touch controls, and Home Assistant entities in one ESPHome YAML file. ESPHome fetches the [ESPectre 3.2.3 component](https://github.com/francescopace/espectre/tree/3.2.3/src/cpp/frontend/esphome/components/espectre) automatically.

## Hardware Mapping

| Function | Pins | Implementation Notes |
|----------|------|----------------------|
| SPI | SCK=`GPIO6`, MISO=`GPIO2`, MOSI=`GPIO7` | Shared bus for LCD, touch panel, and SD card |
| LCD | CS=`GPIO23`, DC=`GPIO24` | 2.8-inch ST7789, 320×240, using ESPHome `mipi_spi` |
| Backlight | `GPIO25` | Active high, controlled by the display component's `enable_pin` |
| Touch panel | CS=`GPIO1` | XPT2046 resistive touch, polling mode |
| SD card | CS=`GPIO10` | Not used by the current firmware |
| RGB LED | `GPIO27` | Not used by the current firmware; can be extended as a motion indicator |
| MCU | ESP32-C5-WROOM-1 | 16 MB Flash, 8 MB PSRAM |

Reference touch calibration range: X: 185–3700, Y: 250–3800. Resistive touch panels vary between units; if the button positions are offset, fine-tune `touchscreen.calibration` in the ESPHome configuration based on the actual readings of your device.

## Visualization Data

The touchscreen and Home Assistant share these ESPHome entities. The three touch zones remain internal to the device. Setting `api.reboot_timeout` to `0s` keeps the display running when no Home Assistant client connects.

| Data or State | ESPHome Entity | Screen Use |
|---------------|----------------|------------|
| Movement score | `movement_sensor` | Adds each valid score to the graph |
| Motion state | `motion_sensor` | Shows `IDLE` or `MOTION` |
| Detection profile | `detector_select` | Shows `lightweight` or `high_accuracy` |
| Threshold | `threshold_number` | Draws the dashed line and accepts touch adjustments |
| Calibration state | `calibration_active_sensor` | Shows `CALIBRATING...` and changes the center button to `...WAIT...` |
| Calibration request | `recalibrate_button` | Starts recalibration |
| Wi-Fi signal | `wifi_signal` | Shows RSSI in dBm |

The default evaluation interval is 250 ms. At four scores per second, the 272-sample buffer holds about 68 seconds of history. The graph scales to the recorded peak and current threshold. Segments above the threshold appear in red, and the rest appear in cyan.

## Screen Layout

```text
┌──────────────────────────────────────────────┐
│ 192.168.1.100   MOTION           lightweight │
├──────────────────────────────────────────────┤
│        ╭─╮          Movement curve (cyan)    │
│       ╱   ╲╭─╮      over-threshold (red)     │
│  - - - - - - - -   Threshold (yellow dash)   │
├──────────────────────────────────────────────┤
│  0.32 mv   0.25 thr                 -55 dBm  │
├────────────┬──────────────────┬──────────────┤
│  THR -0.05 │    CALIBRATE     │  THR +0.05   │
└────────────┴──────────────────┴──────────────┘
```

The header shows `NO WIFI` until the board connects. The motion indicator reads `BOOT` until the first valid state is available, unless calibration is active.

## Touch Interaction

| Button | Action |
|--------|--------|
| `THR -0.05` | Lower the threshold by 0.05, down to 0. |
| `CALIBRATE` | Press `espectre_recalibrate` and show the calibration state. |
| `THR +0.05` | Raise the threshold by 0.05, up to 1. |

The two threshold controls wait for a valid value. Changes take effect immediately and last until recalibration or restart. Keep the room still during calibration.

## Refresh and Shared-SPI Constraints

The LCD and XPT2046 share the SPI bus. The example sets `update_interval: never` on the display. The movement callback only updates the history buffer. A one-second `interval` calls `component.update` on `cyd_display` from the ESPHome main loop.

Keep display writes out of sensor callbacks. A redraw during touch polling can trigger an `spi_master: Cannot acquire bus when a polling transaction is in progress` assertion and restart the device.

## Future Extensions

- Expose the gain-lock state as a diagnostic entity and show it in the status bar.
- Expose the calibration sample count to show real calibration progress.
- Add a diagnostic view of the selected CSI subcarriers.
- Use the on-board RGB LED as a motion indicator.
- Turn off the backlight after prolonged inactivity and wake it with a touch.

Next, see the [ESPectre × NM-CYD-C5 Usage Guide](./espectre-nm-cyd-c5-usage).
