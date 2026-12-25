# HydroMesh

An early flood warning system built on a LoRa mesh. A battery-powered sensor measures the river level and sends it through relay nodes to a gateway, which forwards it to a live web dashboard. The sensor and relay nodes need no internet connection.

```mermaid
flowchart LR
    S[River sensor<br/>XIAO ESP32-S3] -- LoRa 433 MHz --> R1[Router]
    S -. fallback .-> R2[Router]
    R1 --> G[Gateway]
    R2 -.-> G
    G -- Wi-Fi / HTTP --> B[Backend<br/>Express + SQLite]
    B -- WebSocket --> D[Dashboard<br/>React]
```

## Features

- **Low-power sensing:** the sensor node wakes, takes a reading, transmits, and returns to deep sleep. The sleep time is currently 15 seconds.
- **Filtered readings:** each level is the median of five ultrasonic samples, with out-of-range values rejected.
- **Mesh routing:** packets are relayed by intermediate nodes, and the gateway identifies which router delivered each one.
- **Battery monitoring:** charge level comes from a MAX17048 fuel gauge, along with charging status.
- **Live dashboard:** a node map with active routes, a water level chart with warning (270 cm) and danger (320 cm) lines, and a packet log.

## Repository layout

| Path | Contents |
|---|---|
| `firmware/examples/flood_sensor/` | River sensor node |
| `firmware/examples/gateway/` | LoRa to Wi-Fi gateway |
| `firmware/variants/xiao_s3/` | Board pins and build targets |
| `firmware/` (the rest) | The MeshCore library this project is built on |
| `dashboard/` | Web dashboard and backend ([details](dashboard/README.md)) |

## Getting started

### Dashboard

```bash
cd dashboard
npm install
npm run start     # backend, telemetry simulator and frontend together
```

The simulator lets you try the dashboard without any hardware. Use `npm run st` to leave it out when real nodes are connected.

### Firmware

Requires [PlatformIO](https://platformio.org) and Seeed XIAO ESP32-S3 boards with a LoRa radio.

```bash
cd firmware
pio run -e Xiao_S3_sensor   -t upload    # river sensor
pio run -e Xiao_S3_repeater -t upload    # router
pio run -e Xiao_S3_gateway  -t upload    # gateway
```

Before flashing, configure:
- the gateway's Wi-Fi network and dashboard server address
- the sensor and gateway public keys, so that each node trusts the other. Every node prints its own key to the serial monitor on startup.

## Current limitations

- The gateway takes real water level, battery and route data from the sensor packets. The routers' battery values, all signal strengths and the node coordinates sent to the dashboard are fixed values.
- The water level calculation assumes the sensor is mounted 400 cm above the reference level.

## Credits

Project by Nimesh Muthunayaka. The firmware is built on [MeshCore](https://github.com/meshcore-dev/MeshCore) by Scott Powell / rippleradios.com, used under the MIT License ([`firmware/license.txt`](firmware/license.txt)).
