🔥 ESP32 CUSTOM DEVELOPMENT BOARD

<div align="center">ESP32 Development Board

A Custom ESP32-WROOM-32E Development Board Designed Using EasyEDA

"3D PCB" (images/3d%20esp32.png)

"EasyEDA" (https://img.shields.io/badge/Design-EasyEDA-blue)
"ESP32" (https://img.shields.io/badge/Controller-ESP32--WROOM--32E-orange)
"USB" (https://img.shields.io/badge/USB-CP2102N-informational)
"Power" (https://img.shields.io/badge/Voltage-3.3V-green)

</div>---

📖 About The Project

The ESP32 Custom Development Board is a custom-designed development board based on the ESP32-WROOM-32E module.

The board is designed to provide a convenient platform for ESP32 development, featuring USB-to-serial communication, voltage regulation, reset and boot buttons, and a power indicator LED.

The complete circuit schematic and PCB layout were designed using EasyEDA.

This repository contains the PCB design images, schematic, manufacturing files, BOM, Gerber files, Pick-and-Place data, and editable source files.

✨ Features

- ESP32-WROOM-32E microcontroller module.
- USB connector for power and communication.
- CP2102N USB-to-Serial converter.
- AMS1117-3.3 voltage regulator.
- 5V to 3.3V power regulation.
- Dedicated Reset button.
- Boot / User button.
- Power indicator LED.
- GPIO connections.
- Selectable power input.
- Custom PCB layout.

🖼️ Project Preview

3D PCB View

"ESP32 3D PCB" (images/3d%20esp32.png)

PCB Layout

"ESP32 PCB Design" (images/design%20esp32.png)

Circuit Schematic

"📄 View Complete ESP32 Schematic PDF" (images/Schematic.pdf)

⚙️ Hardware Overview

Component| Description
ESP32-WROOM-32E| Main microcontroller
CP2102N| USB-to-Serial converter
AMS1117-3.3| 3.3V voltage regulator
USB Connector| USB power and communication
Reset Button| Resets the ESP32
Boot Button| Boot mode / user input
LED| Power indication
GPIO Pins| External hardware connections

🔌 Power Supply

The board includes a power input selection circuit and a 5V to 3.3V regulation stage.

The AMS1117-3.3 regulator provides the 3.3V supply for the ESP32 circuit.

🔗 USB Communication

The board uses the CP2102N USB-to-Serial converter for communication between the computer and ESP32 module.

This interface supports serial communication and programming workflows.

📂 Repository Structure

ESP32/
│
├── images/
│   ├── 3d esp32.png
│   ├── Schematic.pdf
│   └── design esp32.png
│
├── manufacturing/
│   ├── BOM.csv
│   ├── BOM.md
│   ├── Gerber_ESP32-BOARD_PCB_ESP32-BOARD_2026-11-05.zip
│   └── PickAndPlace_PCB_ESP32-BOARD_2026-11-05.csv
│
├── source file/
│   ├── PCB_PCB_ESP32-BOARD_2026-11-18.json
│   └── SCH_ESP32-BOARD_2026-11-18.json
│
└── README.md

🧩 Bill of Materials (BOM)

The Bill of Materials contains the components required to assemble the ESP32 development board.

File| Description
"BOM.csv" (manufacturing/BOM.csv)| Component list in CSV format
"BOM.md" (manufacturing/BOM.md)| BOM documentation

The BOM includes component information such as designators, values, footprints, and quantities.

🏭 Manufacturing Files

All PCB manufacturing-related files are available in the "manufacturing/" folder.

1. Gerber Files

"📦 Download Gerber ZIP" (manufacturing/Gerber_ESP32-BOARD_PCB_ESP32-BOARD_2026-11-05.zip)

Contains the PCB fabrication export files.

2. Pick and Place File

"📄 Open PickAndPlace CSV" (manufacturing/PickAndPlace_PCB_ESP32-BOARD_2026-11-05.csv)

Contains component placement information used during PCB assembly.

🛠️ Source Files

The editable design exports are available in the "source file/" directory.

File| Description
"PCB JSON" (source%20file/PCB_PCB_ESP32-BOARD_2026-11-18.json)| PCB design source
"Schematic JSON" (source%20file/SCH_ESP32-BOARD_2026-11-18.json)| Circuit schematic source

These files are provided for inspection and further development using a compatible EasyEDA workflow.

🚀 How to Use

1. Clone or download this repository.
2. Open the project images to understand the PCB design.
3. Review the schematic PDF.
4. Check the BOM for component details.
5. Inspect the Gerber files before PCB fabrication.
6. Use the Pick-and-Place file for component placement.
7. Review the source files for further modifications.
8. Verify the power supply and connections before powering the board.

⚠️ Important Notes

- Verify the PCB connections before manufacturing.
- Check component footprints and ratings.
- Confirm the correct input voltage and polarity.
- Verify the 3.3V output before connecting external hardware.
- Hardware testing and prototype assembly are not yet confirmed.

💻 Design Tools

- EasyEDA – Circuit schematic and PCB design.
- Gerber Export – PCB manufacturing.
- BOM Export – Component documentation.
- Pick-and-Place Export – PCB assembly data.

📌 Project Status

- [x] Circuit schematic designed
- [x] PCB layout designed
- [x] 3D PCB design generated
- [x] BOM exported
- [x] Gerber files exported
- [x] Pick-and-Place file exported
- [x] Source files exported
- [ ] PCB prototype assembly
- [ ] Hardware testing

🙌 Acknowledgements

Designed using EasyEDA.

Thanks to the open-source hardware community for inspiration and support.

---

<div align="center">Designed by Lokesh Kuldeep

⭐ If you like this project, consider giving this repository a star!

</div>
