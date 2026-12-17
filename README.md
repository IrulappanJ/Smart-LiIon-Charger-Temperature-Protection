# Smart-LiIon-Charger-Temperature-Protection
Smart Li-ion Battery Charger with Full-Charge Indication and Temperature Protection

# Smart Li-ion Battery Charger with Full-Charge Indication and Temperature Protection

**A Compact PCB Design Using KiCad EDA**

## 1. Project Overview

This project presents a Smart Li-ion Battery Charger designed to integrate battery charging, power management, full-charge indication, audio alerts and battery temperature protection into a compact PCB.

The design combines multiple functional blocks to improve charging status monitoring and provide temperature-based battery protection.

## 2. Key Features

- Li-ion battery charging and power management.
- Full-charge status indication using an LED.
- Audio alert using a buzzer.
- Battery temperature monitoring using an NTC thermistor.
- Temperature-based protection circuit.
- Compact PCB layout with predominantly SMD components.

## 3. System Architecture

The system consists of three main functional blocks:

**Block 1: Battery Charging and Power Management**
- NCP73831 charging controller.
- TPS61202 boost converter.
- Battery and power supply circuitry.

**Block 2: Full-Charge Indication and Audio Alert**
- NE555 timer circuit.
- LED status indication.
- Buzzer-based audio alert.
- Transistor switching circuit.

**Block 3: Battery Temperature Protection**
- NTC 10K thermistor.
- LMV331 comparator.
- MOSFET-based control circuit.

## 4. Hardware Components

| Component | Function |
|---|---|
| NCP73831 | Li-ion charging controller |
| TPS61202 | Boost converter |
| LMV331 | Voltage comparator |
| NE555 | Timer IC |
| BC547 | NPN transistor |
| 2N7002 | N-channel MOSFET |
| NTC 10K | Temperature sensing |
| LED | Charging status indication |
| Buzzer | Audio alert |
| Resistors and Capacitors | Circuit biasing and filtering |
| Schottky Diode | Power circuit |

## 5. PCB Design

The complete circuit schematic and PCB layout were developed using **KiCad EDA**.

Design activities include:
- Schematic capture.
- Component selection and footprint assignment.
- PCB component placement.
- PCB routing.
- 3D PCB visualization.

## 6. Project Gallery

### Circuit Schematic
Complete circuit showing the three functional blocks.

### PCB Layout
PCB component placement and routing design.

### 3D PCB Model
Three-dimensional visualization of the designed PCB.

## 7. Software and Tools

- **KiCad EDA** – Schematic and PCB design.
- **PCB Editor** – Component placement and routing.
- **3D Viewer** – PCB visualization.

## 8. Project Status

**PCB Design: Completed**

Hardware fabrication and functional validation: Pending.

## 9. Applications

- Li-ion battery charging systems.
- Battery monitoring applications.
- Temperature-aware charging system development.
- Electronics and PCB design projects.

## 10. Author

**Irulappan J**

Electronics and Communication Engineering

GitHub: [IrulappanJ](https://github.com/IrulappanJ)

---

*Designed and developed using KiCad EDA.*
