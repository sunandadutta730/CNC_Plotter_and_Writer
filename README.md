# CNC_Plotter_and_Writer# 🖊️ CNC Plotter and Writer

An Arduino-based CNC Pen Plotter that converts digital drawings, images and text into physical drawings using a Cartesian X–Y motion mechanism.

This project demonstrates the integration of **Embedded Systems, Robotics, Computer Numerical Control (CNC), Electronics, Mechanical Design and Software**.

---

## 📌 1. About the Project

The CNC Plotter and Writer is a computer-controlled drawing machine designed to draw images, shapes, lines and text on paper.

The machine uses two perpendicular axes (X and Y) to control the movement of a pen. Stepper motors move the mechanical assembly, while a servo motor controls the pen-up and pen-down mechanism.

The system is controlled using an Arduino UNO with a CNC Shield V3 and GRBL firmware.

### Main Features

- Cartesian X–Y coordinate-based movement.
- Automated drawing using G-code.
- Drawing text, geometric shapes and images.
- Stepper motor-based movement control.
- Servo-controlled pen lifting mechanism.
- Arduino-based embedded control system.
- Compact and low-cost mechanical design.
- Customizable hardware and software architecture.

**Working Area:** Approximately 40 mm × 40 mm for the DVD-drive-based prototype.

---

## ⚙️ 2. How the Project Works

The complete working process follows these steps:

1. **Design:** Create or import an image, shape or text using drawing software.
2. **G-code Generation:** Convert the drawing into G-code instructions.
3. **Command Transmission:** Send the G-code to the Arduino through a USB serial connection.
4. **Processing:** GRBL firmware interprets the commands and generates movement signals.
5. **Motor Control:** The CNC Shield and A4988 drivers control the stepper motors.
6. **Mechanical Movement:** The motors move the pen mechanism along the X and Y axes.
7. **Pen Control:** The servo motor raises and lowers the pen according to the drawing commands.
8. **Output:** The machine reproduces the digital design on paper.

---

## 📁 3. Repository Structure

The repository is organized into separate folders so that users can easily understand the hardware, electronics, software, documentation and project resources.

```text
CNC_Plotter_and_Writer/
│
├── README.md
│
├── hardware/
│   ├── COMPONENTS_LIST.md
│   ├── images/
│   └── mechanical_design/
│
├── circuit/
│   ├── CIRCUIT_DIAGRAM.md
│   ├── circuit_diagram.png
│   └── wiring_diagram.png
│
├── software/
│   ├── SOFTWARE_WORKFLOW.md
│   │
│   └── Code/
│       └── ARDUINO_GRBL_SETUP.md
│
├── images/
│   ├── project_overview.jpg
│   ├── arduino-ide.png
│   ├── grbl-upload.png
│   ├── cnc-shield-v3.png
│   ├── cnc-wiring.png
│   └── ugs-interface.png
│
├── documentation/
│   ├── PROJECT_REPORT.md
│   └── WORKING_PRINCIPLE.md
│
└── demo/
    └── sample_output/
```

*Note: This is the intended documentation structure. Some folders and filenames are organizational placeholders; their presence depends on the files actually committed to the repository.*

---

## 📂 4. Understanding Each Folder and File

### 4.1 Root Directory

| File | Purpose |
|---|---|
| `README.md` | Main project introduction, repository guide and navigation. |

### 4.2 Hardware Folder

The `hardware/` folder contains information about the physical components and mechanical construction.

| File / Folder | Purpose |
|---|---|
| `COMPONENTS_LIST.md` | Complete list of electronic and mechanical components used in the project. |
| `images/` | Photographs of hardware components and assembly. |
| `mechanical_design/` | Mechanical drawings, CAD models and design-related files, when included. |

### 4.3 Circuit Folder

The `circuit/` folder explains the electrical connections between the Arduino, CNC Shield, motor drivers, motors, servo and power supply.

| File | Purpose |
|---|---|
| `CIRCUIT_DIAGRAM.md` | Explanation of the circuit and electrical connections. |
| `circuit_diagram.png` | Visual representation of the circuit. |
| `wiring_diagram.png` | Wiring connections between individual components. |

### 4.4 Software Folder

The `software/` folder contains documentation explaining the software architecture and controller setup.

| File | Purpose |
|---|---|
| `SOFTWARE_WORKFLOW.md` | Explains the complete software workflow, from creating a drawing to executing G-code. |
| `Code/` | Contains controller-related source code or firmware setup resources. |
| `ARDUINO_GRBL_SETUP.md` | Explains the Arduino and GRBL controller setup used in the project. |

### 4.5 Images Folder

The `images/` folder contains visual documentation to help users understand the project.

| Image | Purpose |
|---|---|
| `project_overview.jpg` | Overall view of the completed project. |
| `arduino-ide.png` | Arduino IDE interface. |
| `grbl-upload.png` | GRBL firmware upload process. |
| `cnc-shield-v3.png` | CNC Shield V3 board. |
| `cnc-wiring.png` | Hardware wiring arrangement. |
| `ugs-interface.png` | Universal G-code Sender interface. |

### 4.6 Documentation Folder

This folder contains detailed explanations of the project concepts.

| File | Purpose |
|---|---|
| `PROJECT_REPORT.md` | Complete project description, objectives, implementation and results. |
| `WORKING_PRINCIPLE.md` | Explanation of Cartesian architecture, CNC movement, G-code and working principles. |

### 4.7 Demo Folder

The `demo/` folder contains sample outputs produced by the machine.

It can include:
- Sample drawings.
- Output photographs.
- Test patterns.
- Sample G-code files, when available.

---

## 🔌 5. Main Hardware Components

| Component | Function |
|---|---|
| Arduino UNO | Main microcontroller that runs GRBL firmware. |
| CNC Shield V3 | Interface between Arduino and motor drivers. |
| A4988 Driver | Controls the stepper motor current and movement. |
| Stepper Motors | Produce controlled X-axis and Y-axis movement. |
| DVD Drive Mechanism | Provides the compact linear motion mechanism. |
| Servo Motor (SG90/compatible) | Controls pen lifting and lowering. |
| Limit Switches | Provide reference positions for homing, if installed. |
| DC Power Supply | Supplies power to the motor-driving circuit. |
| Pen Holder | Holds the drawing pen. |
| Mechanical Frame | Supports the complete assembly. |

Refer to `hardware/COMPONENTS_LIST.md` for component-specific information.

---

## 🧠 6. Main Technical Concepts

The following concepts are important for understanding this project:

**Cartesian Coordinate System:** The machine uses two perpendicular axes to determine the position of the pen.

**CNC (Computer Numerical Control):** A method of controlling machine movement through programmed instructions.

**G-code:** A programming language used to describe machine movements and operations.

**GRBL:** Open-source CNC controller firmware that interprets G-code and generates motor-control signals.

**Stepper Motor Control:** Stepper motors move in controlled increments based on electrical pulses.

**Motor Driver:** The A4988 receives control signals and supplies the required current to the stepper motor coils.

**Servo Control:** The servo controls the position of the pen mechanism using a control signal.

**Embedded Systems:** The Arduino acts as the embedded controller connecting software instructions with physical hardware.

---

## 🔄 7. Complete Project Workflow

```text
Digital Drawing / Image
          |
          ▼
   Drawing Software
          |
          ▼
    G-code Generation
          |
          ▼
   Universal G-code Sender
          |
          ▼
       USB Serial
          |
          ▼
      Arduino UNO
      + GRBL Firmware
          |
          ▼
      CNC Shield V3
          |
          ▼
       A4988 Drivers
          |
          ▼
      Stepper Motors
          |
          ▼
      X–Y Movement
          |
          ▼
      Servo Pen Control
          |
          ▼
     Physical Drawing
```

---

## 🎥 8. Project Demonstration and Reference Video

Watch the following video to understand the project demonstration and its working process.

▶️ **[CNC Plotter and Writer – Project Reference Video](https://youtu.be/k1vzT-T8LJA)**

---

## 🎯 9. Project Applications

- Automated handwriting and text drawing.
- Geometric pattern generation.
- Image and logo plotting.
- Educational robotics demonstrations.
- CNC and embedded systems learning.
- Small-scale drawing automation.

---

## 🚀 10. Future Improvements

- Increase the working area.
- Improve drawing accuracy and motor synchronization.
- Add a more reliable homing mechanism.
- Develop a graphical user interface.
- Improve the mechanical structure.
- Add support for additional drawing tools.
- Optimize the G-code execution process.

---

## 👨‍💻 11. Project Purpose

This project was developed to demonstrate the practical integration of electronics, mechanical engineering, embedded programming and computer-controlled automation.

It provides a hands-on understanding of how digital instructions can be converted into physical movement using microcontrollers, motor drivers and mechanical systems.

---

## 📜 12. License

This project uses open-source licensing to encourage learning, collaboration, modification and further development.

Different licences apply to different parts of this repository:

- **Software and original source code:** MIT License.
- **Original hardware designs and circuit diagrams:** CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P-2.0).
- **Original documentation, technical papers and photographs:** Creative Commons Attribution 4.0 International (CC BY 4.0).

Please refer to the respective licence files in the `LICENSES/` directory for the applicable terms.

**Third-party software, libraries, firmware, designs and media remain subject to their respective original licences.**

---

**CNC Plotter and Writer | Arduino | GRBL | Robotics | Embedded Systems | Cartesian CNC**