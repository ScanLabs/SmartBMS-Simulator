# SmartBMS Sim – DALY, JK and JBD BMS simulator on ESP32

<!-- release:start -->
**Latest release: 2.0.4** (28 December 2026) - [release notes](CHANGELOG.md)

**[Install the firmware from your browser on www.ScanLabs.it](https://www.scanlabs.it/install/sim/)**<br>
Connect the board with a USB data cable, choose its type and press **Install**: no flashing tool needed. Use Chrome or Edge on a computer.
It is a complete installation and erases the settings.

**All ScanLabs firmware and web installers:** [www.scanlabs.it/downloads](https://www.scanlabs.it/downloads/)<br>
**Web sites:** [www.ScanLabs.it](https://www.scanlabs.it) - [SmartBMS.it](https://www.smartbms.it)
<!-- release:end -->

Turns a low-cost ESP32 board into a simulated smart BMS. SmartBMS Touch finds it, connects to it and reads it like a
real battery, so you can try dashboards, alarms and MOS switches safely on your desk.

> This repository contains only the public material: ready-to-flash firmware, release notes and
> documentation. The source code is not published. See [LICENSE.md](LICENSE.md) before use.

## Features

- Simulates a **JK**, **DALY** or **JBD** BMS over Bluetooth LE
- 1 to 24 cells, capacity, temperature probes, SOC and current set from a web page
- Simulated alarms: high cell, low cell, over-temperature, charge over-current
- Connection tests: normal, connected without data, disconnected
- Updates itself over the air

**Without Supporter status** the simulator works in 5-minute intervals: 5 minutes active, then 5 minutes paused with
Bluetooth off. Supporters use it without interruptions: https://www.scanlabs.it/supporter/

## Supported hardware

| Firmware | Board |
|---|---|
| `28` | CYD 2.8" 320×240 (ESP32-2432S028) |
| `35-ST7796` | CYD 3.5" 480×320, ST7796 driver |
| `node` | ESP32 NodeMCU (ESP32-WROOM-32), no display: used from its web page |

## Install

- **Browser (recommended):** https://www.scanlabs.it/install/sim/ with Chrome or Edge on a computer.
- **esptool / other flashers:** files in [firmware/](firmware/), see [firmware/README.md](firmware/README.md).

A complete installation erases the settings. To keep them, use the `/update` page of the board.

## After the installation

The board restarts as a simulated BMS and opens its own Wi-Fi access point, **BMS-SIM-xxxx**.

- Connect to the access point and open **http://192.168.4.1** to choose the BMS type (JK, DALY or JBD), the battery values and the alarms.
- Run a Bluetooth scan on SmartBMS Touch: the simulator appears like a real BMS.
- Optional: connect the simulator to your home network from its `/wifi` page. It can then update itself over the air.
- A complete installation **erases the settings**. To update without losing them, use the `/update` page of the simulator.

## Disclaimer

SmartBMS Sim is a ScanLabs **DIY (Do It Yourself)** project, provided free of charge and **without any warranty**:
**use it entirely at your own risk**. Full terms in [LICENSE.md](LICENSE.md).

JK / Jikong, DALY and JBD are trademarks of their respective owners. This project is not affiliated with or endorsed by them.

© 2026 ScanLabs Eng. – www.ScanLabs.it – www.SmartBMS.it
