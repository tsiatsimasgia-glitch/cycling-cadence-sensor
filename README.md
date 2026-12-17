# Project Submission: Smart Dual-Band Cycling Cadence Sensor

## Overview
This project is an open-source, dual-protocol (ANT+ and BLE) cycling cadence sensor designed for triathlon training, built around the Seeed Studio XIAO nRF52840 microcontroller and a KY-003 Hall Effect sensor.

## Visual Documentation
<img width="927" height="580" alt="Screenshot 2026-11-02 4 39 37 PM" src="https://github.com/user-attachments/assets/fb937882-3142-41d5-b6b7-6f373b4d4872" />


## Bill of Materials (BOM)

| Part | Type | Qty | Unit Price (EUR) | Line Total (EUR) | Link | Funding | Purpose |
| :--- | :--- | :---: | :---: | :---: | :--- | :---: | :--- |
| Seeed Studio XIAO nRF52840 | Part | 1 | €18.00 | €18.00 | [Skroutz](https://www.skroutz.gr/s/56684970/Seeed-Studio-Xiao-Nrf52840.html) | Grant | Core microcontroller with native BLE and ANT+ radio support. |
| KY-003 Digital Hall Effect Sensor | Part | 1 | €2.00 | €2.00 | [Skroutz](https://www.skroutz.gr/s/31876151/Optum-Magnitikos-Aisthitiras-KY-003.html) | Grant | High-precision magnetic sensor to register pedal rotations. |
| Battery Holder 1xCR2032 | Part | 1 | €5.00 | €5.00 | [Skroutz](https://www.skroutz.gr/s/30290613/Goobay-Vasi-Mpatarias-56617.html?product_id=316269338&sponsored=listing) | Grant | Ultra-lightweight 3V power delivery matrix for the bike crank. |
| Battery (2x CR2032 Duracell) | Part | 1 | €4.00 | €4.00 | [Skroutz](https://www.skroutz.gr/s/64628022/battery-set-2x-cr2032-duracell-lithium-3v-225mah-20x3-2mm.html) | Grant | Ultra-lightweight 3V power battery. |
| Neodymium Magnets | Part | 1 | €3.00 | €3.00 | [Skroutz](https://www.skroutz.gr/s/64157858/magnitis-diskos-f12x3mm-neodymiou-dynami-elxis-2-5kg.html?product_id=277067241&sponsored=listing) | Grant | Triggers the magnetic sensor to capture a full crank rotation. |
| Shipping | Shipping | 1 | €12.50 | €12.50 | - | Grant | - |
| **Total** | | | | **€44.50** | | | |

## Documentation & Implementation Checklist
- **Firmware:** Located in `/firmware/cadence_sensor.ino` with low-power sleep management.
- **Bill of Materials:** Tracked via `BOM.csv` and the table above.
- **Hardware Circuit:** Simulated and mapped via `/hardware/circuit.json`.
- **3D CAD Assembly & Enclosure:** Custom 3D-printable crank enclosure and mount STL file stored in the root directory / cad folder.
- **Development Environment:** Wokwi simulation and Arduino Cloud Web IDE toolchain.
- 
## 🛠️ System Architecture & Hardware Connections

* **Pin Mapping:** Hall Effect sensor VCC connects to 3V3, GND connects to system ground, and Signal OUT connects to Digital Pin 2 (Hardware Interrupt).
* **Source Layout Configuration:** Complete software wiring paths and board layout mappings are actively tracked under the tracking schematic file path `/hardware/circuit.json`.
* **ChromeOS Workflow:** Circuit nodes simulated via Wokwi browser stacks and compiled using the cloud-based Arduino Web IDE platform.
  <img width="1917" height="935" alt="Screenshot 2026-10-30 4 43 23 PM" src="https://github.com/user-attachments/assets/ee3e269b-c258-4e8b-9516-6d8af6b44315" />

<img width="225" height="225" alt="images" src="https://github.com/user-attachments/assets/aeb7b5d2-1807-4cc3-bcaf-73d19fbf4ecd" />
<img width="927" height="580" alt="Screenshot 2026-11-02 4 39 37 PM" src="https://github.com/user-attachments/assets/2a2478b8-758c-46bf-aa8b-f6003b25897d" />

---
*Built as a high school engineering project funded through Hack Club Forge.*
