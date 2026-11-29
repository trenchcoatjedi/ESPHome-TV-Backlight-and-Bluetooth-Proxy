# ESPHome TV Backlight and Bluetooth Proxy
This repository contains the code, bill of materials and wiring schematic for an ESP32-C3 Super Mini that reads a TV power signal via USB, controls a 24V LED strip mounted to the back of the TV set and also enables Bluetooth proxy functionality. Several effects for the LED strip are also included.

## Features

- Reads TV power state on GPIO10 by detecting 5V USB VBus from TV USB port when energized. 
- Turns the backlight on when the TV's USB port is energized and off when inactive.
- Exposes the TV power sensor and backlight to Home Assistant through the ESPHome API.
- Supports wireless OTA updates and Bluetooth proxying.

## Hardware

- [ESP32-C3 Super Mini](https://www.espboards.dev/esp32/esp32-c3-super-mini/)
- [Non-addressable 24V RGB LED strip](https://www.amazon.com/Tesfish-Waterproof-Changing-Bedroom-Decoration/dp/B0F5WXKKWV)
- [5V to 24V buck converter](https://www.aliexpress.us/item/2251832640225640.html)
- 3x [IRLB8721 MOSFET](https://www.adafruit.com/product/355)
- [USB A Male two wire power connector ](https://www.amazon.com/HCFeng-Pigtail-Extension-Charge-Connector/dp/B0CHVM39WL)
- 3x 220 Ω resistors
- 3x 10K Ω resistors
- 2x 100K Ω resistors
- Breadboard and wires
- USB-C power source rated for at least 5V/2A output

> Links for reference only; this is not an endorsement of any product or retailer.

## Build

- Solder 5V and ground from ESP32-C3 to the buck converter input
- Solder 24V output of buck converter to 24V input on LED Strip
- Solder ESP32-C3 GPIO0 (green channel) to IRLB8721 #1 Gate pin via 220 Ω resistor
- Solder ESP32-C3 GPIO1 (red channel) to IRLB8721 #2 Gate pin via 220 Ω resistor
- Solder ESP32-C3 GPIO3 (blue channel) to IRLB8721 #3 Gate pin via 220 Ω resistor
- Solder 10K Ω resistors across gate and source pins of all three IRLB8721 MOSFETs
- Solder IRLB8721 #1 Drain pin to green (G) input on LED Strip
- Solder IRLB8721 #2 Drain pin to red (R) input on LED Strip
- Solder IRLB8721 #3 Drain pin to blue (B) input on LED Strip
- Solder USB A Male Connector Power wire to ESP32-C3 GPIO10 via 100K Ω resistor
- Solder ESP32-C3 GPIO10 to Ground via 100K Ω resistor
- Solder source pin of all three IRLB8721 MOSFETs to Ground
- Solder USB A Male Connector Ground wire to Ground
- Solder buck converter ground output to Ground

## Operation

Plug the USB A male connector into a USB A port on the TV while it is powered off. **Ensure the chosen TV USB A port is NOT ENERGIZED before powering on the ESP32-C3 Super Mini!** Then power the ESP32-C3 Super Mini via the on-board USB-C connector. 

> **Electrical safety:** ESP32 GPIOs are not 5V tolerant. 

The `TV Power` binary sensor reads GPIO10 and is on when the TV's USB port is energized. This sensor is only useful if the USB A port is not energized when the TV is powered off...otherwise this sensor will always read on even if the panel is off. No internal pull-up or pull-down is enabled on GPIO10, so the external circuit needs 100K Ω resistors needed to step down the voltage to 3.3V logic levels. 50 ms delayed-on and delayed-off filters suppress brief transitions.

When the sensor turns on, the light is set to white at full brightness. When it turns off, the light is turned off.

Bluetooth proxy is always active regardless of light/TV power state as long as the ESP32-C3 Super Mini is powered on.

## Setup

1. Save the ESPHome YAML as `tv-light.yaml` or copy the contents to a new ESPHome Project
2. Add Wi-Fi credentials to ESPHome’s `secrets.yaml`:

   ```yaml
   wifi_ssid: "your-wifi-name"
   wifi_password: "your-wifi-password"
   ```

3. Connect the ESP32-C3 Super Mini over USB and flash the configuration with ESPHome.
4. Once it joins Wi-Fi, add it through Home Assistant’s ESPHome integration. Later updates can use OTA.

## Home Assistant entities

| Entity | Type | Purpose |
|---|---|---|
| TV Power | Binary sensor | Reports GPIO10 state; power device class. |
| TV Backlight | RGB light | Controls light power, brightness and three LED channels. |

The light uses `RESTORE_DEFAULT_OFF:` it restores a saved state when available, otherwise defaults off. Flash preferences are written at most once per 24 hours.

## Bluetooth proxy

`bluetooth_proxy:` enables forwarding of Bluetooth advertisements to Home Assistant. Reception depends on placement and radio conditions.

## GPIO map

| Function | GPIO | Details |
|---|---:|---|
| Green LED | 0 | LEDC PWM |
| Red LED | 1 | LEDC PWM |
| Blue LED | 3 | LEDC PWM |
| TV power input | 10 | Digital input, no internal pull resistor |

## Other settings

This device uses ESP-IDF, debug logging, fast Wi-Fi connection, 8.5 dB Wi-Fi output power and disables Wi-Fi power saving for better Wi-Fi performance on the ESP32-C3 Super Mini to enhance Wi-Fi performance without the need for the antenna modification. The ESP-IDF options include BLE feature flags.

## Troubleshooting

- **Unexpected sensor changes:** Check the GPIO10 signal is stable and correctly biased.
- **Incorrect colors:** Verify channel wiring and LED type. Using the ESPHome `max_power:` filter on one or more color channels may be necessary.
- **Wi-Fi issues:** Check the secret names, credentials, coverage, and network compatibility.
- **Bluetooth devices not detected:** Check Home Assistant proxy setup and reposition the ESP32.

## License

MIT License

