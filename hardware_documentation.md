# Hardware Documentation — Portable Mini Generator

**Team:** Zasper (Abiskar Poudel, Sayuz Shrestha, Safal Acharya, Nigita Acharya)  
**Institution:** Amarsingh (Grade 11)  
**Event:** Pokhara Hackathon — December 20, 2026  

This file documents the actual physical hardware of the **Portable Mini Generator** prototype: a lightweight **black cardboard enclosure** housing a **16V battery pack**, **speed controller**, and **synchronous motor** (internal gears removed) driving a top-mounted **bulb holder** and **white AC power socket**.

---

## 1. Schematics (Block & Electrical Diagram)

The prototype uses a purely electromechanical power path with no microcontroller, sensors, rectifier, or electronic oscillator installed in this revision.

```text
[ +16V Battery Pack ] ──► [ Speed Controller ] ──► [ Synchronous Motor ] ──┬──► [ Top Bulb Holder & Bulb ]
         (DC)                 (Manual Control)       (Internal Gears       │
                                                        Removed — AC Out)  └──► [ White AC Power Socket ]
```

- **DC Input Side:** The 16V battery pack connects to the input terminals of the speed controller.
- **AC Output Side:** The synchronous motor's coil and magnet assembly act as the AC generator core, wired directly in parallel to the top-mounted bulb holder and white AC power socket.

---

## 2. Enclosure & Mechanical Layout (CAD Overview)

Rather than a 3D-printed chassis, this prototype uses a compact, lightweight rectangular **black cardboard box**:

- **Top Panel:**
  - **Speed Controller:** Mounted on the top surface for smooth manual start, stop, and speed control.
  - **Bulb Holder & Bulb:** Mounted upright for clear visual output demonstration.
  - **White AC Power Socket:** Mounted next to the speed controller for demonstration loads.
- **Internal Compartment:**
  - Houses the **16V battery pack** and battery connector.
  - Houses the **synchronous motor** (internal gears removed).
  - Organizes all **insulated jumper wires** secured with **electrical tape**.

---

## 3. Bill of Materials (BOM)

Every component listed below is physically present inside the constructed prototype.

| Component | Category | Qty | Role in Prototype |
| :--- | :--- | :---: | :--- |
| **Synchronous Motor** | Generation | 1 | Main generator core (internal gears removed) producing AC output |
| **16V Battery Pack & Connector** | Power Source | 1 | Supplies DC input power inside the enclosure |
| **Speed Controller** | Control | 1 | Regulates input power flow and motor speed smoothly |
| **Bulb & Bulb Holder** | Output Load | 1 | Top-mounted visual demonstration load |
| **White AC Power Socket** | Output Port | 1 | Top-panel outlet wired to the generator output |
| **Black Cardboard Enclosure** | Structure & Safety | 1 | Lightweight housing containing all internal parts |
| **Connecting Wires & Tape** | Wiring & Assembly | 1 set | Insulated jumper wires and electrical tape securing connections |

---

## 4. Wiring Guide

1. **Power Input:** Connect the **16V Battery Pack** (via its battery connector) to the **Speed Controller** input terminals (`+` and `−`).
2. **Controlled Drive:** Connect the **Speed Controller** output to the **Synchronous Motor** input so turning the controller smoothly adjusts operation.
3. **Output Loads:** Run insulated jumper wires from the **Synchronous Motor** AC output terminals to:
   - The **Bulb Holder** (top panel).
   - The **White AC Power Socket** (top panel, next to the speed controller).
4. **Insulation:** Wrap all exposed wire joints and terminals securely with **electrical tape**.

---

## 5. Safety & Operational Notes

- Keep the **black cardboard enclosure closed** during operation.
- Avoid touching exposed terminals or moving shafts while powered.
- Do **not** plug phones or household mains appliances directly into an unregulated salvaged synchronous-motor output.
- Keep the cardboard housing away from moisture and excessive heat.