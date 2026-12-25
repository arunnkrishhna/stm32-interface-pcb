# STM32 Data Acquisition (DAQ) Interface PCB — Baja Vehicle
<img width="1877" height="1221" alt="Screenshot 2026-06-30 at 12 16 57 PM" src="https://github.com/user-attachments/assets/b304f18c-4674-45ea-82b2-2d117b89d425" />


A **2-layer rectangular interface PCB** designed in **KiCad** for the data acquisition (DAQ) system of a Baja vehicle, built during my time in the automotive club.

---

## System Architecture
The vehicle's data acquisition architecture was structured into **two nodes**:
- **Main Node**
- **Sub-Node**

An off-the-shelf **STM32 microcontroller development board** served as the main controller, while this custom PCB acted as the central **interface board** allowing direct plug-and-play sensor connections.

---

## Key Design Features
- **Direct Sensor Interfacing:** Dedicated connectors laid out for plugging sensor pins directly into the board
- **Signal Conditioning:** Integrated pull-up and pull-down resistors for reliable sensor signaling
- **Power Architecture:** Structured power distribution routing across the interface board
- **PCB Specifications:**
  - **EDA Tool:** KiCad
  - **Layer Stackup:** 2-Layer PCB
  - **Form Factor:** Rectangular layout

---

## Schematics, Layout & Proof
<!-- Drag and drop your KiCad schematic, PCB layout, or 3D viewer screenshots below this line -->
<img width="1470" height="956" alt="sc3" src="https://github.com/user-attachments/assets/a029dd59-73a4-41bd-9bd3-b6d25024fc86" />

<img width="1470" height="956" alt="sc4" src="https://github.com/user-attachments/assets/1f6d8ed4-9758-4d36-82d4-2c7c579e79f9" />
