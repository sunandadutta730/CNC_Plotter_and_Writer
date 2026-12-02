# 💻 CNC Plotter and Writer – Complete Software Workflow

Welcome to the software documentation of the **CNC Plotter and Writer Project**!

This document explains the complete software architecture, the purpose of each software component, the folder structure, and how all the software works together to operate the CNC Plotter.

It is designed to help beginners understand the complete workflow, from creating a design to producing the final drawing using the CNC machine.

---

## 🚀 1. Overview of the Software System

The CNC Plotter uses different software applications to create designs, prepare machine instructions, communicate with the controller and operate the hardware.

The complete software workflow is divided into four main stages:

1. **Code Editor** – Arduino programming and GRBL firmware setup.
2. **Designer (CAD)** – Creating drawings, shapes and vector designs.
3. **G-code Preparation** – Converting designs into machine-readable instructions.
4. **Controller (CAM)** – Sending G-code instructions to the CNC machine.

### 🔄 Complete Software Workflow

```mermaid
flowchart TD
    A["💻 1. CODE EDITOR<br/>Arduino IDE + GRBL"] 
    B["🎨 2. DESIGNER (CAD)<br/>Inkscape + CAD Software"]
    C["⚙️ 3. G-CODE PREPARATION<br/>4xiDraw Extension"]
    D["🎮 4. CONTROLLER (CAM)<br/>Universal G-code Sender"]

    E["Arduino UNO + CNC Shield V3"]
    F["Stepper Drivers + Motors"]
    G["✏️ CNC Plotter Drawing Output"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G

    style A fill:#164e63,color:#fff
    style B fill:#1d4ed8,color:#fff
    style C fill:#7c3aed,color:#fff
    style D fill:#047857,color:#fff
    style G fill:#b45309,color:#fff
```

---

## 📂 2. Project Folder Structure

The project is organized into separate folders to make the documentation, software resources, hardware files and demonstrations easy to understand.

### Main Repository Structure

```text
CNC_Plotter_and_Writer/
│
├── hardware/
│   └── Hardware components, wiring,
│       circuit diagrams and mechanical files
│
├── software/
│   │
│   ├── Code_editor/
│   │   └── Code_editor_Setup.md
│   │
│   ├── Control (CAM)/
│   │   └── UGS_Setup.md
│   │
│   ├── Design (CAD)/
│   │   ├── 4xiDraw & km laser/
│   │   │
│   │   ├── CAD_Software_Setup.md
│   │   │
│   │   └── Plotter_Softwares_Setup.md
│   │
│   └── SOFTWARE_WORKFLOW.md
│
├── vedio/
│   ├── 3d & plotter.mp4
│   └── cnc plotter.mp4
│
└── README.md
```

### 📁 Folder Explanation

| Folder / File | Description |
|---|---|
| `hardware/` | Contains CNC machine hardware documentation and related resources. |
| `software/` | Contains all software installation guides and workflows. |
| `Code_editor/` | Arduino IDE and GRBL firmware setup documentation. |
| `Design (CAD)/` | CAD software, Inkscape and design-related documentation. |
| `4xiDraw & km laser/` | Resources related to the 4xiDraw and KM Laser software extensions. |
| `Control (CAM)/` | Universal G-code Sender installation and operating instructions. |
| `vedio/` | Contains project demonstration videos. |
| `README.md` | Main project introduction and documentation index. |

---

## 💻 3. Stage 1 – Code Editor (Arduino IDE)

**Software:** Arduino IDE

**Documentation:** `Code_editor/Code_editor_Setup.md`

**Download:** https://www.arduino.cc/en/software

Arduino IDE is used to program the Arduino UNO microcontroller.

In this project, Arduino IDE is primarily used to install and upload GRBL firmware.

### Main Functions

- Install Arduino IDE.
- Connect Arduino UNO to the computer.
- Install the GRBL library.
- Configure the Arduino board and COM port.
- Upload GRBL firmware.
- Verify successful firmware installation.

### Working Process

```text
Arduino IDE
     |
     v
Install GRBL Library
     |
     v
Open grblUpload Example
     |
     v
Select Arduino UNO
     |
     v
Select COM Port
     |
     v
Upload GRBL Firmware
     |
     v
Arduino UNO Ready
```

**Output:** Arduino UNO becomes a GRBL-compatible CNC controller.

---

## 🎨 4. Stage 2 – Designer (CAD)

**Software:** Inkscape and supporting CAD applications.

**Documentation:** `Design (CAD)/CAD_Software_Setup.md`

**Download:** https://inkscape.org/

The CAD stage is used to create the design that the CNC Plotter will draw.

Inkscape is a vector graphics editor that allows users to create shapes, text, logos and drawings.

### Main Functions

- Create vector drawings.
- Import images.
- Convert images into vector paths.
- Create text-based designs.
- Edit shapes and outlines.
- Set drawing dimensions.
- Prepare designs for CNC plotting.

### Working Process

```text
Open Inkscape
      |
      v
Create or Import Design
      |
      v
Edit Shapes and Text
      |
      v
Convert Objects into Paths
      |
      v
Check Drawing Dimensions
      |
      v
Design Ready
```

**Output:** A vector-based design ready for G-code preparation.

### Additional Design Software

The project may also use other CAD applications for mechanical design and component modelling.

These applications are documented separately in the CAD software guide.

---

## ⚙️ 5. Stage 3 – G-code Preparation

**Software:** 4xiDraw Extension and supporting plotting software.

**Documentation:** `Design (CAD)/Plotter_Softwares_Setup.md`

**Extension Resources:**

- 4xiDraw: https://github.com/bullestock/4xidraw
- Modified version: https://github.com/MaxRev-Dev/4xidraw

This stage prepares the vector drawing for the CNC machine.

The 4xiDraw extension is used with compatible Inkscape versions to communicate with a GRBL-based drawing machine.

### Main Functions

- Prepare vector paths.
- Configure plotting operations.
- Set drawing parameters.
- Configure pen movement where supported.
- Generate or transmit compatible machine instructions.
- Prepare the drawing for execution.

### Working Process

```text
Vector Design
      |
      v
Open 4xiDraw Extension
      |
      v
Configure Plotting Settings
      |
      v
Prepare Machine Instructions
      |
      v
Compatible G-code / Machine Commands
      |
      v
Ready for Controller
```

**Output:** Machine-compatible instructions for the CNC Plotter.

> Note: The original 4xiDraw extension is designed to control compatible drawing machines directly. It is not automatically interchangeable with every standalone G-code exporter. For the separate UGS workflow, use a G-code file generated by an exporter compatible with your GRBL firmware.

---

## 🎮 6. Stage 4 – Controller (CAM)

**Software:** Universal G-code Sender (UGS)

**Documentation:** `Control (CAM)/UGS_Setup.md`

**Official Website:** https://universalgcodesender.com/

**GitHub:** https://github.com/winder/Universal-G-Code-Sender

Universal G-code Sender is used to communicate with the GRBL controller and execute G-code instructions.

It acts as the interface between the computer and the CNC machine.

### Main Functions

- Connect Arduino UNO through USB.
- Select the correct COM port.
- Configure baud rate.
- Load G-code files.
- Preview drawing paths.
- Manually control machine movement.
- Start and monitor drawing operations.
- Pause and resume jobs.
- Inspect GRBL settings.

### Working Process

```text
Open UGS
    |
    v
Connect Arduino UNO
    |
    v
Select COM Port
    |
    v
Select GRBL Controller
    |
    v
Set Baud Rate (115200)
    |
    v
Load G-code File
    |
    v
Preview Drawing
    |
    v
Start CNC Operation
    |
    v
Monitor Machine
```

**Output:** G-code instructions are sent to the Arduino controller to operate the CNC Plotter.

---

## 🔩 7. How All Software Works Together

The complete software system works as a sequence of operations.

Each software application has a specific responsibility.

| Stage | Software | Main Responsibility |
|---|---|---|
| 1 | Arduino IDE | Upload GRBL firmware to Arduino UNO. |
| 2 | Inkscape | Create and edit vector designs. |
| 3 | 4xiDraw / Compatible G-code Exporter | Prepare machine instructions. |
| 4 | UGS | Send G-code to the GRBL controller. |
| 5 | Arduino + GRBL | Interpret instructions and control the machine. |

### Complete Software-to-Hardware Communication

```mermaid
flowchart TD
    A["Arduino IDE"] --> B["GRBL Firmware"]
    B --> C["Arduino UNO + CNC Shield"]

    D["Inkscape"] --> E["Vector Design"]
    E --> F["4xiDraw / G-code Exporter"]
    F --> G["G-code File"]

    G --> H["Universal G-code Sender"]
    C <--> H

    C --> I["A4988 Motor Drivers"]
    I --> J["NEMA 17 Stepper Motors"]
    J --> K["X and Y Axis Movement"]
    K --> L["Pen Mechanism"]
    L --> M["Final Drawing"]

    style A fill:#164e63,color:#fff
    style D fill:#1d4ed8,color:#fff
    style F fill:#7c3aed,color:#fff
    style H fill:#047857,color:#fff
    style M fill:#b45309,color:#fff
```

---

## 🎥 8. Project Demonstration

The following videos demonstrate the CNC Plotter project and its working process.

### Video 1 – CNC Plotter Demonstration

**Watch the machine in operation:**

https://youtu.be/I4omT2L9aI8

### Video 2 – Complete Project Demonstration

The project repository also contains demonstration videos inside:

`vedio/`

- `3d & plotter.mp4`
- `cnc plotter.mp4`

These videos provide a practical understanding of the completed machine and its operation.

---

## 📚 9. Documentation Navigation

Use the following guides to understand each part of the software system.

| Documentation | Location | What You Will Learn |
|---|---|---|
| Arduino IDE Setup | `software/Code_editor/Code_editor_Setup.md` | Arduino IDE, GRBL installation and firmware upload. |
| CAD Software Setup | `software/Design (CAD)/CAD_Software_Setup.md` | CAD software installation and design preparation. |
| Plotter Software Setup | `software/Design (CAD)/Plotter_Softwares_Setup.md` | Inkscape and 4xiDraw setup. |
| UGS Setup | `software/Control (CAM)/UGS_Setup.md` | UGS installation, connection and CNC control. |
| Software Workflow | `software/SOFTWARE_WORKFLOW.md` | Complete software architecture and working process. |

---

## 🛠️ 10. Software Setup Checklist

Before operating the CNC Plotter, verify the following:

- [ ] Arduino IDE installed.
- [ ] GRBL firmware uploaded to Arduino UNO.
- [ ] CNC Shield V3 connected correctly.
- [ ] Stepper drivers configured.
- [ ] Inkscape installed.
- [ ] 4xiDraw extension installed if using that workflow.
- [ ] CAD design prepared.
- [ ] Compatible G-code generated.
- [ ] UGS installed.
- [ ] Arduino connected to UGS.
- [ ] GRBL communication verified.
- [ ] CNC machine calibrated.
- [ ] Test drawing completed successfully.

---

## 🎯 11. Final Result

The complete software workflow allows the user to:

1. Program the Arduino controller.
2. Create custom vector designs.
3. Prepare machine instructions.
4. Communicate with the CNC controller.
5. Control the movement of the CNC machine.
6. Produce automated drawings.

**From digital design to physical drawing – the complete CNC Plotter workflow!**

---

### ⚡ Happy Building & Happy Making!

*Part of the CNC Plotter and Writer Project.*

