# Setup & Dependencies Guide — Portable Mini Generator

**Team:** Zasper (Abiskar Poudel, Sayuz Shrestha, Safal Acharya, Nigita Acharya)  
**Institution:** Amarsingh (Grade 11)  
**Event:** Pokhara Hackathon — December 20, 2026

---

## 1. Software Dependencies (`requirements.txt` / `package.json`)

This project is a **purely electromechanical hardware prototype** paired with static HTML/Markdown documentation. It does **not** use Python, Node.js, React, Arduino firmware, or external software libraries.

* **`requirements.txt`:** *Not applicable* (no Python packages required).
* **`package.json`:** *Not applicable* (no npm/Node.js packages or build step required).
* **Microcontroller / IDE:** *None required* (no Arduino, ESP32, or sensor code is installed in this revision).

### Viewing the Web Presentation & Documentation
To run or present the HTML website and documentation locally (100% offline):
* **Required Software:** Any modern web browser (Google Chrome, Microsoft Edge, Firefox, or Brave).
* **Setup Steps:**
  1. Download or clone the repository.
  2. Double-click `portable_generator_hackathon-v2.html` (or `documentation.html`) to open it directly in your browser.
  3. To export as PDF: press `Ctrl + P` (`Cmd + P` on Mac) &rarr; select **Save as PDF** &rarr; enable **Background graphics** &rarr; click **Save**.

---

## 2. Physical Hardware Setup & Pre-Demo Checklist

Before demonstrating the **Black Cardboard Enclosure** prototype to judges:

1. **Inspect Wiring & Insulation:** Confirm all insulated jumper wires connecting the **16V battery pack**, **speed controller**, **synchronous motor**, **bulb holder**, and **white AC power socket** are tight and wrapped with electrical tape.
2. **Secure the Enclosure:** Ensure the **black cardboard box** is closed so moving shafts and internal terminals remain covered during operation.
3. **Environment Check:** Keep the cardboard housing away from water, damp surfaces, and excessive heat.
4. **Power-On Test:** Slowly adjust the top-panel **speed controller** from OFF to ON and verify that the **top-mounted bulb** lights up smoothly.
5. **Safety Reminder:** Do **not** plug mobile phones or household mains appliances into the unregulated AC demonstration socket.