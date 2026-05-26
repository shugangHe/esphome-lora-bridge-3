# esphome-lora-bridge
A custom ESPHome component that turns an ESP32 (or any ESP with UART) into a **LoRa gateway** for managing up to 32 LoRa devices (private Class A/B/C)
It communicates with a LoRa module (GD405) via AT commands over UART and integrates seamlessly with Home Assistant through the ESPHome API.

## Features

- **Up to 32 sub‑devices** – each can be a valve (switch), battery sensor, RSSI sensor, busy flag (binary sensor), and last‑seen timestamp (text sensor).
- **Automatic entity generation** – based on `max_nodes`, creates all entities with clean, indexed names.
- **Persistent configuration** – device list, channel, and gateway ID are saved in ESP32 flash (NVS).
- **Command retry & timeout** – reliable valve control with up to 3 retries and per‑device timeout (based on Class B slot interval).
- **Offline data caching** – uplink data (battery, valve state, etc.) is queued when Wi‑Fi/API is down and flushed automatically when connectivity returns.
- **AT command queue** – prevents overloading the LoRa module.
- **Home Assistant service** – `set_config` to dynamically add/remove devices, change channel or gateway ID without re‑flashing.

## Hardware Requirements

- An ESP32‑based board (e.g., ESP32‑C6, ESP32‑S3, etc.) with at least one UART.
- A LoRa module that supports the AT command set used in this component (AT+START, AT+DEVITEM, AT+CHANNEL, AT+GTWID, AT+DDN, AT+DUP, etc.).
- Wiring:
  - LoRa TX → ESP RX (e.g., GPIO16)
  - LoRa RX → ESP TX (e.g., GPIO17)
  - Common GND


## Installation

### 1. Prepare your ESPHome project

Create a new ESPHome device or edit an existing YAML configuration.

### 2. Add the external component

Reference this repository using `external_components`:

```yaml
external_components:
  - source: github://shugangHe/esphome-lora-bridge-3
    components: [lora_bridge]

