# Project Submission: Smart Dual-Band Cycling Cadence Sensor

## Overview
This project is an open-source, dual-protocol (ANT+ and BLE) cycling cadence sensor designed for triathlon training, built around the Seeed Studio XIAO nRF52840 microcontroller and a KY-003 Hall Effect sensor.

## Visual Documentation
![3D Enclosure Render](cad/cadence-render.png)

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
