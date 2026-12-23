# STM32 Environmental Monitoring Node

An STM32F401RE-based environmental telemetry project. The firmware reads temperature, pressure and relative humidity from a **BME280** sensor over I²C, sends diagnostic output over UART, and publishes JSON telemetry through an ESP8266 Wi-Fi module to an MQTT broker.

> **Sensor note:** The source project in the IoT lab repository is built around the BME280, not the SHT31. This repository preserves that source rather than silently replacing the sensor driver. The BME280 values are read from the sensor by the supplied Bosch driver; this is not the separate SHT31 mock-library exercise.

## Hardware

- STM32F401RE Nucleo board
- BME280 environmental sensor (I²C address detected at 0x76 or 0x77)
- ESP8266 / Wemos D1 mini running compatible AT firmware
- USB connection for serial monitoring (ST-LINK VCP or USB-to-UART)

## Architecture

```text
BME280 --I2C1--> STM32F401RE --USART1 / AT commands--> ESP8266
                                                        |
                                                      Wi-Fi
                                                        |
                                                  MQTT broker
                                                        |
                                                   Node-RED
                                                  Dashboard/API

STM32 USART2 -------------------------------------> PuTTY
                                                   Diagnostics
```

## Wiring

| Signal | STM32F401RE | Destination |
|---|---|---|
| I²C SCL | PB6 | BME280 SCL |
| I²C SDA | PB7 | BME280 SDA |
| USART1 TX | PA9 | ESP8266 RX |
| USART1 RX | PA10 | ESP8266 TX |
| USART2 TX | PA2 | Serial adapter RX |
| USART2 RX | PA3 | Serial adapter TX |
| Ground | GND | Common ground |

Use common ground for all modules. Verify the ESP8266 board's logic-level and power requirements before connecting it to the Nucleo. The I²C pins are configured with pull-ups in the CubeMX project.

## Firmware behaviour

1. Initialize HAL, system clock, GPIO, I²C1, USART1 and USART2.
2. Probe the BME280 at the supported 7-bit addresses (0x76 and 0x77).
3. Initialize the Bosch BME280 Sensor API and configure temperature, pressure and humidity oversampling.
4. Initialize the ESP8266 in station mode and connect it to the configured Wi-Fi network.
5. Open a TCP connection to the MQTT broker and send an MQTT CONNECT packet using the included `ESPLib`.
6. Read the sensor and publish a JSON payload every five seconds.
7. Print sensor values and status messages through USART2 for terminal monitoring.

## MQTT configuration

| Setting | Value |
|---|---|
| Broker | `broker.emqx.io` |
| Port | `1883` (TCP) |
| Client ID | `STM32_BME280_Device01` |
| Topic | `college/weather/bme280` |
| QoS | 0 |
| Publish interval | 5 seconds |

Example payload shape:

```json
{
  "temperature": 25.00,
  "pressure": 1008.50,
  "humidity": 55.00
}
```

The numbers above illustrate the message format only; actual values are populated from the sensor readings.

## Wi-Fi configuration

Edit `Core/Inc/app_config.h` locally:

```c
#define WIFI_SSID       "YOUR_WIFI_SSID"
#define WIFI_PASSWORD   "YOUR_WIFI_PASSWORD"
```

Never commit real Wi-Fi credentials, API tokens or other secrets. The committed file contains placeholders.

## Project contents

- `Core/Inc/` – application headers, BME280 API headers, ESP8266/MQTT declarations and HAL configuration.
- `Core/Src/` – main firmware, BME280 driver, ESP8266/MQTT implementation and STM32 support files.
- `MDK-ARM/startup_stm32f401xe.s` – Cortex-M startup assembly.
- `STM32_Environmental_Monitoring.ioc` – STM32CubeMX configuration for the STM32F401RE target.

The STM32Cube HAL and CMSIS vendor packages are not duplicated in this repository. Use STM32CubeMX with the STM32F4 firmware package to generate the project support files and select the Keil MDK-ARM toolchain. The CubeMX configuration records the peripheral setup; the generated project should be checked against the include paths and source dependencies before building.

## Build and run

1. Install STM32CubeMX and the STM32F4 firmware package, plus the STM32F401RE device pack in Keil MDK-ARM.
2. Open `STM32_Environmental_Monitoring.ioc` in STM32CubeMX.
3. Select **MDK-ARM** as the toolchain and generate the project into this repository (or a separate build directory).
4. Ensure the generated project includes the files under `Core/` and the STM32F4 HAL/CMSIS dependencies.
5. Replace the Wi-Fi placeholders in `Core/Inc/app_config.h` locally.
6. Build with the ARM Compiler 6 toolchain and program the Nucleo board.
7. Open PuTTY on the Nucleo virtual COM port at **115200 baud, 8-N-1**, then reset the board.

## Node-RED

The firmware publishes JSON to `college/weather/bme280`. Configure an MQTT-in node to subscribe to this topic, parse the JSON payload and connect it to dashboard widgets or an API flow.

The original lab source describes the Node-RED/dashboard/API stage, but does not include a Node-RED flow export or API server source. Those assets are therefore not represented as committed implementation files here.

## Validation status

This repository contains the source files and CubeMX configuration copied from the CAT 15 project in the IoT lab repository, plus this standalone project documentation. The source archive's README states that it had not been rebuilt in the assistant's environment. Rebuild with the installed toolchain and verify the sensor, Wi-Fi, MQTT and dashboard path on the actual hardware before treating the complete pipeline as validated.

## Source

Project firmware and configuration originated from [Git-paradox/25011102008_FIoT_Lab](https://github.com/Git-paradox/25011102008_FIoT_Lab/tree/main/STM32/CAT15/TASK15).
