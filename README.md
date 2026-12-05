# ESP32 CAN-Bus & LoRa Vehicle Gateway

A unified, dual-core automotive CAN-Bus telemetry and long-range LoRa remote-start controller built for the **ESP32** using the **Arduino IDE**. Combines the ESP32's built-in **Two-Wire Automotive Interface (TWAI / CAN 2.0B)** and an SPI **LoRa RF transceiver** (SX1276 / SX1262) onto a single companion board—providing real-time OBD-II/CAN vehicle telemetry, authenticated press-and-hold remote engine start/stop, and direct **UART2 (`Serial2`)** control of **Relay 7 (`GPIO 12`)** and **Relay 8 (`GPIO 13`)** on the **[ESP32 Multi-Core Vehicle Light Controller](../VehicleLightController)**.

## Overview

By hosting both the CAN-Bus interface and the LoRa wireless receiver on one dedicated ESP32 powered directly from the primary board's `5V` rail, the gateway requires no external relay modules—driving **Relay 7** (`IGN1` Ignition / Run) and **Relay 8** (`CRANK` Starter Solenoid) on the main 8-channel relay board using its existing `CMD_RELAY7_ON/OFF` and `CMD_RELAY8_ON/OFF` UART2 commands while validating all vehicle safety interlocks locally on the CAN bus.

## Key Features

* **Dual-Core FreeRTOS Task Separation:**
  * **Core 1 (`APP_CPU` — Real-Time CAN-Bus & Remote Start Engine):** Runs high-priority TWAI CAN reception/PID polling (`can_bus_task`), safety interlock validation, and deterministic starter cranking/runtime supervision (`remote_start_task`).
  * **Core 0 (`PRO_CPU` — LoRa RF, UART2 Bridge & Diagnostics):** Handles SPI LoRa packet RX/TX and rolling-code authentication (`lora_rf_task`), bidirectional `115200` baud `Serial2` framing (`uart2_task`), Hardware Task Watchdog & bus-off recovery (`supervisor_task`), and asynchronous Serial logging (`log_worker_task`).
* **CAN-Bus / OBD-II Vehicle Telemetry:**
  * Supports `125 kbps`, `250 kbps`, `500 kbps` (default OBD-II), and `1 Mbps` CAN bus speeds via the built-in ESP32 TWAI peripheral + **SN65HVD230** transceiver.
  * Decodes **Engine RPM**, **Vehicle Speed**, **Transmission Gear (`Park` / `Neutral` / `Drive`)**, **Coolant Temperature**, and **Hood / Door / Brake Switch** states using passive manufacturer broadcast frames or active OBD-II Mode `01` PID requests.
* **Long-Range LoRa Remote Start & Wireless Fob Control:**
  * Requires a sustained **press-and-hold to start** (`~1.5 s`) and **press-and-hold to stop** (`~1.5 s`) from a paired LoRa key fob to prevent accidental pocket triggers.
  * Uses encrypted payloads with monotonic rolling-counter replay protection and sends two-way status acknowledgments back to the fob (`Cranking`, `Engine Running`, `Time Remaining`, `Stopped`, or `Interlock Fault`).
* **Primary Board Relay 7 & Relay 8 Remote Start Sequencing:**
  * Controls **Relay 7 (`GPIO 12` — Ignition / Run)** and **Relay 8 (`GPIO 13` — Starter Crank)** on the main Vehicle Light Controller via `CMD_RELAY7_ON/OFF` and `CMD_RELAY8_ON/OFF` over UART2.
  * Verifies **Park / Neutral** gear, **Hood Closed**, **Brake Pedal Released**, and **Engine Stopped (`0 RPM`)** locally before energizing Ignition or Starter relays.
  * Cuts starter cranking power (`CMD_RELAY8_OFF`) immediately once CAN RPM reaches `>= 600 RPM` (with hardware `PCNT` tachometer pulse fallback on `GPIO 34` for non-CAN vehicles).
  * Immediately shuts down the engine (`CMD_RELAY7_OFF` + `CMD_RELAY8_OFF`) if the brake pedal is pressed before key takeover, the hood opens, the vehicle shifts out of Park/Neutral, the engine stalls, or the idle runtime limit (`15 min` default) expires.
* **Direct Point-to-Point UART2 Bridge (`Serial2`):**
  * Communicates at `115200` baud `8N1` with the **Vehicle Light Controller** using `$<CMD_ID>,<VALUE>*<XOR_HEX>\n`.
  * Drives a `LOW` start-bit on `TX2` (`GPIO 17`) to wake the main Vehicle Light Controller from ESP32 Light Sleep before sending `CMD_RELAY7_ON` / `CMD_RELAY8_ON`.

## Architecture

| Core | Assigned FreeRTOS Tasks | Priority | Role |
| :--- | :--- | :--- | :--- |
| **Core 1 (`APP_CPU`)** | `can_bus_task` | `10` (High) | TWAI CAN RX/TX frame polling, OBD-II PID queries, and vehicle state decoding |
| **Core 1 (`APP_CPU`)** | `remote_start_task` | `8` (Med-High) | Safety interlock checks, Relay 7 (`IGN`) & Relay 8 (`CRANK`) sequencing, RPM cutoff, and runtime timer |
| **Core 1 (`APP_CPU`)** | `event_router_task` | `6` (Medium) | Coordinates CAN states, LoRa commands, and outbound UART2 relay commands |
| **Core 0 (`PRO_CPU`)** | `lora_rf_task` | `7` (Medium) | SPI LoRa RX interrupt handler, packet decryption/auth, and fob ACK TX |
| **Core 0 (`PRO_CPU`)** | `uart2_task` | `5` (Normal) | Bidirectional `Serial2` XOR-checksummed frame bridge to Vehicle Light Controller |
| **Core 0 (`PRO_CPU`)** | `supervisor_task` | `4` (Normal) | CAN bus-off recovery and Hardware Task Watchdog (`esp_task_wdt`) |
| **Core 0 (`PRO_CPU`)** | `log_worker_task` | `2` (Low) | Asynchronous Serial diagnostic logging |

## Repository Structure

```text
├── VehicleGateway.ino              # Entry point: initialization & loopTask cleanup
├── config.hpp / config.cpp         # GPIO definitions, CAN/LoRa constants, and runtime settings
├── can_bus.hpp / can_bus.cpp       # ESP32 TWAI CAN driver, OBD-II PIDs & broadcast decoders
├── lora_rf.hpp / lora_rf.cpp       # RadioLib SX1276/SX1262 packet RX/TX & rolling-code auth
├── remote_start.hpp / .cpp         # Multi-stage starter state machine & safety interlocks
├── uart.hpp / uart.cpp             # Bidirectional Serial2 XOR-checksummed bridge to Light Controller
├── supervisor.hpp / supervisor.cpp # Dual-core Hardware Task Watchdog & bus-off recovery
└── logging.hpp / logging.cpp       # Non-blocking FreeRTOS Serial logger
```

## Hardware Components

* **Gateway Microcontroller:** ESP32-WROOM-32E / ESP32 DevKitC (3.3V logic, zero onboard relays required)
* **CAN-Bus Transceiver:** SN65HVD230 3.3V CAN Transceiver Module (`CAN_H` / `CAN_L` wired to vehicle OBD-II Pins 6 & 14)
* **LoRa RF Module:** SX1276 (`915 MHz` NA / `868 MHz` EU) or SX1262 SPI Transceiver
* **Primary Relay Actuation:** Uses onboard **Relay 7 (`GPIO 12`)** and **Relay 8 (`GPIO 13`)** on the main Vehicle Light Controller board *(use high-current automotive slave relays if vehicle ignition/starter circuits exceed onboard relay ratings)*
* **Power Supply:** Powered by the `5V` rail of the primary Vehicle Light Controller board *(disconnect `5V` jumper when flashing via USB)*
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

### 3. Primary Board Link (`Power` + `UART2`) & Optional Hardwired Fallbacks

| Function | Gateway ESP32 Pin | Primary Board Pin / Signal | Notes |
| :--- | :--- | :--- | :--- |
| **5V Power Input** | `5V` (`VIN`) | Primary `5V` Rail | Uses onboard 3.3V regulator *(disconnect while USB flashing)* |
| **Common Ground** | `GND` | Primary `GND` | Required shared power & UART2 reference |
| **UART2 TX (`TX2`)** | `GPIO 17` | Primary `GPIO 15` (`RX`) | `115200` baud `8N1` (wakes main ESP32 from Light Sleep) |
| **UART2 RX (`RX2`)** | `GPIO 16` | Primary `GPIO 23` (`TX`) | `115200` baud `8N1` (receives Ignition, Brake & Sleep state) |
| **Hood Pin Switch** | `GPIO 33` | Input (Pull-up) | Optional active-LOW hood switch if not on CAN bus |
| **Park / Neutral Safety** | `GPIO 35` | Input (10k pull-up) | Optional input-only fallback if gear is not on CAN bus |
| **Tachometer Pulse Input** | `GPIO 34` | Input (Opto/Divider) | Optional `PCNT` pulse counter fallback if RPM is not on CAN bus |

### 4. Primary Board Relay Assignments

| Primary Board Relay | Primary GPIO | Remote Start Circuit | UART2 Commands |
| :--- | :--- | :--- | :--- |
| **Relay 7 (`OutRelay7`)** | `GPIO 12` | Ignition / Run (`IGN1`) | `CMD_RELAY7_ON` (`21`) / `CMD_RELAY7_OFF` (`22`) |
| **Relay 8 (`OutRelay8`)** | `GPIO 13` | Starter Solenoid (`CRANK`) | `CMD_RELAY8_ON` (`23`) / `CMD_RELAY8_OFF` (`24`) |

## UART2 Wire Protocol

```text
\$<CMD_ID>,<VALUE>*<XOR_HEX>\n
```

| Direction | Command Name | ID | `<VALUE>` Payload | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Main -> Gateway** | `CMD_BRAKE_ON` / `OFF` | `11` / `12` | `0` | Physical brake pedal status (cancels remote start if key not in `ON`) |
| **Main -> Gateway** | `CMD_IGNITION_ON` / `OFF` | `17` / `18` | `0` | Physical key-in-ignition takeover & OBD-II polling state |
| **Main -> Gateway** | `CMD_SLEEP_ENTER` / `WAKE_UP` | `19` / `20` | `0` | Main controller Light-Sleep state |
| **Gateway -> Main** | `CMD_RELAY7_ON` / `OFF` | `21` / `22` | `0` | Energizes / releases **Relay 7 (`GPIO 12` — Ignition / Run)** |
| **Gateway -> Main** | `CMD_RELAY8_ON` / `OFF` | `23` / `24` | `0` | Energizes / releases **Relay 8 (`GPIO 13` — Starter Crank)** |

## Getting Started (Arduino IDE)

1. Install **ESP32 Arduino Core 3.x / ESP-IDF 5.x** (includes built-in `driver/twai.h` CAN driver and `driver/pcnt.h` pulse counter).
2. Install **RadioLib** (by Jan Gromeš) via **Sketch > Include Library > Manage Libraries**.
3. Configure your vehicle's CAN bitrate (`500000` bps default), CAN IDs / OBD-II PIDs, LoRa regional frequency (`915.0E6` or `868.0E6`), and shared AES/HMAC fob key in `config.hpp`.
4. Wire `5V`, `GND`, `TX2` (`GPIO 17`), and `RX2` (`GPIO 16`) directly to the primary **Vehicle Light Controller** (`5V`, `GND`, `GPIO 15`, `GPIO 23`).

## Roadmap

* [ ] Implement TWAI CAN-Bus driver with automatic bus-off recovery and passive/active OBD-II PID decoding (`RPM`, `Gear`, `Hood`, `Speed`)
* [ ] Implement RadioLib SX1276/SX1262 driver with encrypted rolling-code fob packets and two-way ACK telemetry
* [ ] Implement multi-stage remote start state machine (`PREHEAT -> CRANK -> RUNNING -> COOLDOWN/STOP`) driving `CMD_RELAY7_ON/OFF` and `CMD_RELAY8_ON/OFF` with CAN/PCNT RPM cutoff
* [ ] Build companion handheld ESP32 + LoRa OLED/LED key fob transmitter sketch

## Automotive Safety Disclaimer

> **WARNING:** Remote engine starting systems carry inherent safety and carbon-monoxide risks. **Never** install a remote starter on a manual-transmission vehicle unless a certified neutral-safety reservation mode is implemented and verified. Always install a physical hood pin switch to disable remote starting during engine bay maintenance, never run a vehicle unattended inside an enclosed garage, and use high-current automotive slave relays if vehicle ignition/starter circuits exceed the main board's relay current ratings.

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
