ESP32 Board PCB

This is my ESP32 Board PCB project, designed using EasyEDA Pro.

I made this board to work with the ESP32 module. It includes a USB port for connecting the board to a computer and GPIO pins for connecting other components.

The main idea behind this project is to create a custom PCB that is easy to understand, modify and use for learning and development.

PCB Features

- USB port for computer connection.
- GPIO pins for external connections.
- Custom PCB layout.
- Component placement and routing.
- ESP32-based board design.
- Schematic and PCB design files included.
- Manufacturing files available for PCB fabrication.

PCB Design

-> PCB Layout

![ESP32 PCB Layout](images/design%20esp32.png)

-> 3d design
![ESP32 PCB 3d](images/3d%20esp32.png)

## Schematic Diagram

[View ESP32 Schematic (PDF)](./images/Schematic.pdf)

Project Files

The repository is organized as follows:

ESP32/
│
├── images/
│   ├── 3d esp32.png
│   └── design esp32.png
│
├── esp33.pdf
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

Manufacturing Files

Manufacturing Files

All manufacturing files are available for download below.

- "Download Gerber Manufacturing Files (ZIP)" (https://github.com/lokeshkuldeep100-web/ESP32/raw/refs/heads/main/manufacturing/Gerber_ESP32-BOARD_PCB_ESP32-BOARD_2026-11-05.zip)

- "Download Bill of Materials (BOM.csv)" (https://github.com/lokeshkuldeep100-web/ESP32/raw/refs/heads/main/manufacturing/BOM.csv)

- "Download BOM Documentation (BOM.md)" (https://github.com/lokeshkuldeep100-web/ESP32/raw/refs/heads/main/manufacturing/BOM.md)

- "Download Pick and Place File (CSV)" (https://github.com/lokeshkuldeep100-web/ESP32/raw/refs/heads/main/manufacturing/PickAndPlace_PCB_ESP32-BOARD_2026-11-05.csv)

What are these files used for?

1. Gerber Files

These files contain the PCB manufacturing information, such as copper layers, solder mask and board outline. You can upload the Gerber ZIP to a PCB manufacturing service to request fabrication.

2. BOM (Bill of Materials)

The BOM CSV contains the component information required to assemble the PCB, including component references and available part details.

3. Pick and Place (CPL)

The Pick and Place file provides component placement information for automated PCB assembly.

4. BOM Documentation

The BOM Markdown file provides additional component information in a readable format.

Original Source Files

The original design files are available for download below.

- [Download PCB Design Source (JSON)](https://github.com/lokeshkuldeep100-web/ESP32/raw/refs/heads/main/source%20file/PCB_PCB_ESP32-BOARD_2026-11-18.json?download=1)

- [Download Schematic Source (JSON)](https://github.com/lokeshkuldeep100-web/ESP32/raw/refs/heads/main/source%20file/SCH_ESP32-BOARD_2026-11-18.json?download=1)

These files can be downloaded and imported into EasyEDA.

You can use them to:

- View the original PCB layout.
- Understand circuit connections.
- Explore component placement.
- Modify the design according to your requirements.
- Create your own version of the board.

How to Open the Project

To open the original design:

1. Download the PCB and schematic JSON files from the "source file" folder.
2. Open EasyEDA.
3. Use the import/open project option to import the downloaded design files.
4. Open the schematic to understand the circuit.
5. Open the PCB layout to explore component placement and routing.
6. Make changes if required.

You can use EasyEDA Pro to explore and modify the design.

How to Manufacture the PCB

If you want to manufacture this board, follow these steps:

1. Download the Gerber ZIP file from the manufacturing folder.
2. Upload it to your preferred PCB manufacturing service.
3. Check the board preview, dimensions and layer information.
4. Review the BOM to identify the required components.
5. Use the Pick and Place CSV if you are arranging automated assembly.
6. Verify all component specifications before ordering or assembling the board.

Important: Always verify that the Gerber, BOM and Pick and Place files match the same final PCB revision before manufacturing.

PCB Design Video

Here are the videos showing the PCB design process:

"PCB Design Process Video 1" (https://cdn.hackclub.com/01a1d09a-723f-780f-a0f8-03a1b240105b/video%201.mp4)

"PCB Design Process Video 2" (https://cdn.hackclub.com/01a1d08f-d2ad-721d-ab4f-6fc8f06b153c/video.mp4)

Tools Used

- EasyEDA Pro
- LCSC Component Library

Open Source Project

This project is shared so that other students, developers and electronics enthusiasts can explore the design and learn from it.

You are welcome to:

- Download the project files.
- Study the PCB and schematic.
- Modify the design for your own experiments.
- Improve the design.
- Share suggestions and feedback.

If you make improvements or find any issues, feel free to contribute by sharing your suggestions.

AI Disclosure

I used AI a little bit to solve some errors and fix problems during development.

The project was designed and developed by me. I did the main work myself and used AI only for small help when needed.

---

Thanks for checking out my ESP32 Board PCB project!
