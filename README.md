# ESP32 CAN-Bus & LoRa Vehicle Gateway

A unified, dual-core automotive CAN-Bus telemetry and long-range LoRa remote-start controller built for the **ESP32** using the **Arduino IDE**. Combines the ESP32's built-in **Two-Wire Automotive Interface (TWAI / CAN 2.0B)** and an SPI **LoRa RF transceiver** (SX1276 / SX1262) onto a single companion board—reading all vehicle telemetry and safety interlocks directly from the CAN bus and sending `CMD_RELAY7_ON/OFF` and `CMD_RELAY8_ON/OFF` commands over **UART2 (`Serial2`)** to the **[ESP32 Multi-Core Vehicle Light Controller](../VehicleLightController)**.

## Overview

By hosting both the CAN-Bus interface and the LoRa wireless receiver on one dedicated ESP32 powered directly from the primary board's `5V` rail, the gateway requires **zero onboard relays and zero hardwired analog sensor taps**—pulling RPM, transmission gear, hood/door status, and brake pedal state directly from the vehicle's CAN bus while sending simple relay ON/OFF commands (`CMD_RELAY7_ON/OFF`, `CMD_RELAY8_ON/OFF`) over **UART2** to the main Vehicle Light Controller.

## Key Features

* **Dual-Core FreeRTOS Task Separation:**
  * **Core 1 (`APP_CPU` — Real-Time CAN-Bus & Remote Start Engine):** Runs high-priority TWAI CAN reception/PID polling (`can_bus_task`), CAN safety interlock validation, and deterministic starter cranking/runtime supervision (`remote_start_task`).
  * **Core 0 (`PRO_CPU` — LoRa RF, UART2 Bridge & Diagnostics):** Handles SPI LoRa packet RX/TX and rolling-code authentication (`lora_rf_task`), `115200` baud `Serial2` framing (`uart2_task`), Hardware Task Watchdog & bus-off recovery (`supervisor_task`), and asynchronous Serial logging (`log_worker_task`).
* **100% CAN-Bus / OBD-II Vehicle Telemetry:**
  * Supports `125 kbps`, `250 kbps`, `500 kbps` (default OBD-II), and `1 Mbps` CAN bus speeds via the built-in ESP32 TWAI peripheral + **SN65HVD230** transceiver.
  * Decodes **Engine RPM**, **Vehicle Speed**, **Transmission Gear (`Park` / `Neutral` / `Drive`)**, **Coolant Temperature**, and **Hood / Door / Brake Switch** states directly from the CAN bus using passive manufacturer broadcast frames or active OBD-II Mode `01` PID requests.
* **Long-Range LoRa Remote Start & Wireless Fob Control:**
  * Requires a sustained **press-and-hold to start** (`~1.5 s`) and **press-and-hold to stop** (`~1.5 s`) from a paired LoRa key fob to prevent accidental pocket triggers.
  * Uses encrypted payloads with monotonic rolling-counter replay protection and sends two-way status acknowledgments back to the fob (`Cranking`, `Engine Running`, `Time Remaining`, `Stopped`, or `Interlock Fault`).
* **UART2 Remote Start Sequencing:**
  * Sends `CMD_RELAY7_ON/OFF` and `CMD_RELAY8_ON/OFF` over UART2 to the main Vehicle Light Controller (which handles all physical relay switching).
  * Verifies **Park / Neutral** gear, **Hood Closed**, **Brake Pedal Released**, and **Engine Stopped (`0 RPM`)** over CAN before sending start commands.
  * Cuts starter cranking (`CMD_RELAY8_OFF`) immediately once CAN RPM reaches `>= 600 RPM`.
  * Immediately sends shutdown commands (`CMD_RELAY7_OFF` + `CMD_RELAY8_OFF`) if the brake pedal is pressed before key takeover, the hood opens, the vehicle shifts out of Park/Neutral, the engine stalls, or the idle runtime limit (`15 min` default) expires.
* **Direct Point-to-Point UART2 Bridge (`Serial2`):**
  * Communicates at `115200` baud `8N1` with the **Vehicle Light Controller** using `$<CMD_ID>,<VALUE>*<XOR_HEX>\n`.
  * Drives a `LOW` start-bit on `TX2` (`GPIO 17`) to wake the main Vehicle Light Controller from ESP32 Light Sleep before sending commands.

## Architecture

| Core | Assigned FreeRTOS Tasks | Priority | Role |
| :--- | :--- | :--- | :--- |
| **Core 1 (`APP_CPU`)** | `can_bus_task` | `10` (High) | TWAI CAN RX/TX frame polling, OBD-II PID queries, and vehicle state decoding |
| **Core 1 (`APP_CPU`)** | `remote_start_task` | `8` (Med-High) | CAN safety interlock checks, crank/run sequencing, RPM cutoff, and runtime timer |
| **Core 1 (`APP_CPU`)** | `event_router_task` | `6` (Medium) | Coordinates CAN states, LoRa commands, and outbound UART2 commands |
| **Core 0 (`PRO_CPU`)** | `lora_rf_task` | `7` (Medium) | SPI LoRa RX interrupt handler, packet decryption/auth, and fob ACK TX |
| **Core 0 (`PRO_CPU`)** | `uart2_task` | `5` (Normal) | `Serial2` XOR-checksummed frame bridge to Vehicle Light Controller |
| **Core 0 (`PRO_CPU`)** | `supervisor_task` | `4` (Normal) | CAN bus-off recovery and Hardware Task Watchdog (`esp_task_wdt`) |
| **Core 0 (`PRO_CPU`)** | `log_worker_task` | `2` (Low) | Asynchronous Serial diagnostic logging |

## Repository Structure

```text
├── VehicleGateway.ino              # Entry point: initialization & loopTask cleanup
├── config.hpp / config.cpp         # GPIO definitions, CAN/LoRa constants, and runtime settings
├── can_bus.hpp / can_bus.cpp       # ESP32 TWAI CAN driver, OBD-II PIDs & broadcast decoders
├── lora_rf.hpp / lora_rf.cpp       # RadioLib SX1276/SX1262 packet RX/TX & rolling-code auth
├── remote_start.hpp / .cpp         # Multi-stage starter state machine & CAN safety interlocks
├── uart.hpp / uart.cpp             # Serial2 XOR-checksummed bridge to Light Controller
├── supervisor.hpp / supervisor.cpp # Dual-core Hardware Task Watchdog & bus-off recovery
└── logging.hpp / logging.cpp       # Non-blocking FreeRTOS Serial logger
```

## Hardware Components

* **Gateway Microcontroller:** ESP32-WROOM-32E / ESP32 DevKitC (3.3V logic, zero onboard relays or hardwired switches)
* **CAN-Bus Transceiver:** SN65HVD230 3.3V CAN Transceiver Module (`CAN_H` / `CAN_L` wired to vehicle OBD-II Pins 6 & 14)
* **LoRa RF Module:** SX1276 (`915 MHz` NA / `868 MHz` EU) or SX1262 SPI Transceiver
* **Power Supply:** Powered by the `5V` rail of the primary board *(disconnect `5V` jumper when flashing via USB)*
## Pinout Configuration

### 1. SN65HVD230 CAN-Bus Transceiver (ESP32 TWAI)

| Transceiver Pin | ESP32 GPIO | Notes |
| :--- | :--- | :--- |
| **VCC / GND** | `3V3` / `GND` | 3.3V regulated supply & common ground |
| **CTX (TX)** | `GPIO 5` | TWAI CAN TX (`kCanTxPin`) |
| **CRX (RX)** | `GPIO 4` | TWAI CAN RX (`kCanRxPin`) |

### 2. LoRa SPI Transceiver (SX1276 / SX1262)

| LoRa Pin | ESP32 GPIO | Notes |
| :--- | :--- | :--- |
| **VCC / GND** | `3V3` / `GND` | 3.3V regulated supply only (do not connect 5V) |
| **SCK** | `GPIO 18` | Hardware VSPI Clock |
| **MISO** | `GPIO 19` | Hardware VSPI MISO |
| **MOSI** | `GPIO 23` | Hardware VSPI MOSI |
| **NSS (CS)** | `GPIO 15` | SPI Chip Select (`kLoraCsPin`) |
| **RST** | `GPIO 14` | LoRa Hardware Reset (`kLoraRstPin`) |
| **DIO0 / IRQ** | `GPIO 26` | Packet RX/TX Done Interrupt (`kLoraIrqPin`) |

### 3. Primary Board Link (`Power` + `UART2`)

| Function | Gateway ESP32 Pin | Primary Board Pin | Notes |
| :--- | :--- | :--- | :--- |
| **5V Power Input** | `5V` (`VIN`) | Primary `5V` Rail | Uses onboard 3.3V regulator *(disconnect while USB flashing)* |
| **Common Ground** | `GND` | Primary `GND` | Required shared power & UART2 reference |
| **UART2 TX (`TX2`)** | `GPIO 17` | Primary `GPIO 15` (`RX`) | `115200` baud `8N1` (wakes main ESP32 from Light Sleep) |
| **UART2 RX (`RX2`)** | `GPIO 16` | Primary `GPIO 23` (`TX`) | `115200` baud `8N1` (receives Ignition & Brake pedal events) |

## UART2 Wire Protocol

```text
\$<CMD_ID>,<VALUE>*<XOR_HEX>\n
```

| Direction | Command Name | ID | `<VALUE>` Payload | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Main -> Gateway** | `CMD_BRAKE_ON` | `11` | `0` | Physical brake pedal pressed (cancels remote start if key not in `ON`) |
| **Main -> Gateway** | `CMD_BRAKE_OFF` | `12` | `0` | Physical brake pedal released |
| **Main -> Gateway** | `CMD_IGNITION_ON` | `17` | `0` | Physical key turned ON (hands off remote start to key & enables active OBD-II polling) |
| **Main -> Gateway** | `CMD_IGNITION_OFF` | `18` | `0` | Physical key turned OFF |
| **Gateway -> Main** | `CMD_RELAY7_ON` | `21` | `0` | Requests **Relay 7 ON** on main controller |
| **Gateway -> Main** | `CMD_RELAY7_OFF` | `22` | `0` | Requests **Relay 7 OFF** on main controller |
| **Gateway -> Main** | `CMD_RELAY8_ON` | `23` | `0` | Requests **Relay 8 ON** on main controller |
| **Gateway -> Main** | `CMD_RELAY8_OFF` | `24` | `0` | Requests **Relay 8 OFF** on main controller |

## Getting Started (Arduino IDE)

1. Install **ESP32 Arduino Core 3.x / ESP-IDF 5.x** (includes built-in `driver/twai.h` CAN driver).
2. Install **RadioLib** (by Jan Gromeš) via **Sketch > Include Library > Manage Libraries**.
3. Configure your vehicle's CAN bitrate (`500000` bps default), CAN IDs / OBD-II PIDs, LoRa regional frequency (`915.0E6` or `868.0E6`), and shared AES/HMAC fob key in `config.hpp`.
4. Wire `5V`, `GND`, `TX2` (`GPIO 17`), and `RX2` (`GPIO 16`) directly to the primary **Vehicle Light Controller** (`5V`, `GND`, `GPIO 15`, `GPIO 23`).

## Roadmap

* [ ] Implement TWAI CAN-Bus driver with automatic bus-off recovery and passive/active OBD-II PID decoding (`RPM`, `Gear`, `Hood`, `Brake`, `Speed`)
* [ ] Implement RadioLib SX1276/SX1262 driver with encrypted rolling-code fob packets and two-way ACK telemetry
* [ ] Implement multi-stage remote start state machine (`PREHEAT -> CRANK -> RUNNING -> COOLDOWN/STOP`) sending `CMD_RELAY7_ON/OFF` and `CMD_RELAY8_ON/OFF` over UART2 with CAN RPM cutoff and `CMD_BRAKE_ON` / `CMD_IGNITION_ON` takeover/cutoff
* [ ] Build companion handheld ESP32 + LoRa OLED/LED key fob transmitter sketch

## Automotive Safety Disclaimer

> **WARNING:** Remote engine starting systems carry inherent safety and carbon-monoxide risks. **Never** install a remote starter on a manual-transmission vehicle unless a certified neutral-safety reservation mode is implemented and verified. Ensure your vehicle reports hood-ajar status over CAN bus (or install a physical hood pin interlock) so remote starting is disabled during engine bay maintenance, never run a vehicle unattended inside an enclosed garage, and ensure all high-current vehicle ignition/starter circuits driven by the main controller are properly fused and rated.

## Contributing

Contributions, bug reports, and feature requests are welcome. All contributions submitted to this repository are governed by the same **AGPL-3.0** license.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/imu-braking-threshold`)
3. Commit your changes (`git commit -m 'Add configurable G-force braking threshold'`)
4. Push to the branch (`git push origin feature/imu-braking-threshold`)
5. Open a Pull Request


## License & Attribution

**ESP32 Multi-Core Vehicle Light Controller**  
Copyright (C) 2026 Rocky Andersen

This firmware is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See the [LICENSE](./LICENSE) file for the full legal text.

### Summary of Terms
* **Keep Source Open:** If you modify this firmware, distribute it on hardware, or connect it to a network/web interface, you must release the complete corresponding source code under the same AGPL-3.0 license.
* **No Hardware Lockdowns:** Commercial hardware running this firmware must allow end-users to flash modified versions of the code.
* **Preserve Credit:** All original copyright notices, author attributions, and license texts must remain intact in any copies or derivative works.

### Commercial Licensing
If you are a business or hardware manufacturer looking to integrate this firmware into a proprietary, closed-source commercial product without AGPL-3.0 obligations, please contact Rocky Andersen (`rlandersen@net-shadow.net`) to inquire about a private commercial license.
