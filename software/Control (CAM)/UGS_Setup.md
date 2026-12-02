# ⚙️ Universal G-code Sender (UGS) – Installation & Setup Guide

Welcome to the **Universal G-code Sender (UGS) Setup Guide** for the CNC Plotter and Writer project!

This guide explains how to download, install, configure and operate Universal G-code Sender (UGS) to control an Arduino-based CNC Plotter.

Whether you are a beginner or working with CNC machines for the first time, follow these steps to get started.

---

## 📌 1. What is Universal G-code Sender?

**Universal G-code Sender (UGS)** is a free, open-source, cross-platform application used to communicate with CNC controllers.

It sends G-code instructions from a computer to a CNC machine through a USB serial connection.

### Why do we use UGS in this project?

In our CNC Plotter project, UGS is used to:

- Connect the computer to the Arduino CNC controller.
- Send G-code files to the CNC machine.
- Control X-axis and Y-axis movement.
- Manually move the machine using Jog controls.
- Configure and inspect GRBL settings.
- Monitor machine status.
- Start, pause and stop machine operations.

### How does UGS work?

The overall process is:

```text
          INKSCAPE
              |
              v
       Generate G-code
              |
              v
             UGS
              |
         USB Connection
              |
              v
       ARDUINO UNO
              |
              v
         CNC SHIELD
              |
              v
        MOTOR DRIVERS
              |
              v
        STEPPER MOTORS
              |
              v
        CNC PLOTTER
              |
              v
       DRAWING OUTPUT
```

---

## 📥 2. Download Universal G-code Sender

UGS is free and available for Windows, Linux and macOS.

### Official Website

https://universalgcodesender.com/

### Official GitHub Repository

https://github.com/winder/Universal-G-Code-Sender

### Download Latest Release

https://github.com/winder/Universal-G-Code-Sender/releases

### Recommended Version

**UGS Platform – Windows 64-bit**

Download the Windows 64-bit UGS Platform package from the latest GitHub release.

### Installation Steps

1. Open the official GitHub Releases page.
2. Find the latest stable release.
3. Locate the **UGS Platform – Windows 64-bit** download.
4. Download the ZIP package.
5. Extract the ZIP file.
6. Open the extracted folder.
7. Navigate to the `bin` folder.
8. Run:

   `ugsplatform64.exe`

9. Wait for the application to launch.

**Note:** UGS Platform is available as a self-contained application. Follow the release instructions if your selected package specifies additional requirements.

---

## 🔌 3. Prepare the Arduino CNC Controller

Before connecting UGS, make sure your Arduino is ready.

### Required Components

- Arduino UNO
- CNC Shield V3
- A4988 Stepper Motor Drivers
- Stepper Motors
- External Motor Power Supply
- USB Data Cable
- CNC Plotter Hardware

### Step 1: Install Arduino IDE

Download Arduino IDE:

https://www.arduino.cc/en/software

### Step 2: Install GRBL Firmware

GRBL is the firmware that allows the Arduino to interpret G-code commands and control the CNC machine.

Official GRBL Repository:

https://github.com/gnea/grbl

Installation process:

1. Download the GRBL repository ZIP.
2. Extract the downloaded folder.
3. Copy the `grbl` library into your Arduino libraries directory.
4. Restart Arduino IDE.
5. Navigate to **File → Examples → grbl → grblUpload**.
6. Select the correct Arduino board.
7. Select the correct COM port.
8. Click Upload.

After uploading, the Arduino is ready to communicate with a compatible G-code sender.

**Important:** Make sure the firmware is compatible with your CNC Shield and pen-lifting mechanism. A standard GRBL installation does not automatically support every servo-based pen configuration.

---

## 🔗 4. Connect UGS to Arduino

Now we will connect the CNC Plotter to UGS.

### Step 1: Connect the USB Cable

1. Connect Arduino UNO to your computer using a USB data cable.
2. Open Windows Device Manager.
3. Expand **Ports (COM & LPT)**.
4. Identify the Arduino COM port.

Example:

```text
Arduino Uno (COM3)
```

Your COM port may be different.

### Step 2: Open Universal G-code Sender

1. Launch UGS Platform.
2. Locate the connection settings.
3. Select the correct serial port.
4. Select the GRBL controller.
5. Set the baud rate.

### Recommended Connection Settings

| Setting | Value |
|---|---|
| Controller | GRBL |
| Serial Port | Your Arduino COM port |
| Baud Rate | 115200 |
| Connection | Serial / USB |
| Firmware | Compatible GRBL |

**Important:** The reference documentation for this project specifies a baud rate of **115200**.

### Step 3: Connect

Click the **Connect** button.

If the connection is successful, UGS should display a GRBL response and machine status.

Example:

```text
Grbl 1.1
[MSG:'$H'|'$X' to unlock]
```

The exact message depends on the installed firmware.

---

## 🎮 5. Understanding UGS Controls

UGS provides several controls for operating the CNC machine.

### A. Jog Controls

Jogging means manually moving the CNC machine along its axes.

You can use the Jog controls to:

- Move the X-axis left and right.
- Move the Y-axis forward and backward.
- Move the Z-axis up and down, if supported.
- Adjust the movement distance.
- Adjust the jogging speed.

**Before testing:**

1. Select a small movement distance.
2. Test the X-axis.
3. Test the Y-axis.
4. Verify the direction of movement.
5. Confirm that the motors are moving correctly.

Never use a large jogging distance before verifying the machine's travel limits.

### B. Machine Coordinate System

A CNC machine uses coordinates to identify its position.

| Axis | Movement |
|---|---|
| X-axis | Left and right |
| Y-axis | Forward and backward |
| Z-axis | Up and down |

For our plotter, the X and Y axes control the drawing position, while the pen-lifting mechanism controls whether the pen touches the paper.

### C. Zero Position

Zero position is the reference point from which the machine measures its movement.

Before starting a drawing:

1. Move the machine to the desired starting position.
2. Confirm that the pen is positioned correctly.
3. Set the appropriate work-coordinate zero using the UGS controls.
4. Verify the displayed coordinates.

**Note:** Work zero and machine home are different. Do not confuse them.

---

## 🏠 6. GRBL Commands Used in UGS

UGS provides a command console where you can send GRBL commands manually.

The following commands are useful for this project.

| Command | Function |
|---|---|
| `$$` | Display GRBL settings |
| `$#` | Display coordinate parameters |
| `$G` | Display parser state |
| `$I` | Display firmware information |
| `$C` | Toggle G-code checking mode |
| `$X` | Unlock an alarm state |
| `$H` | Run the homing cycle |
| `~` | Resume a feed hold |
| `!` | Feed hold / pause motion |
| `?` | Request machine status |
| `Ctrl + X` | Soft reset GRBL |

### Important Commands

**1. Check GRBL Settings**

```text
$$
```

This displays the machine configuration.

**2. Check Machine Status**

```text
?
```

This displays the current machine status.

**3. Unlock the Machine**

```text
$X
```

This clears a GRBL alarm lock when the cause has been addressed.

**4. Home the Machine**

```text
$H
```

This runs the homing cycle.

Only use this if your machine has correctly configured and functioning limit switches.

**5. Pause Machine Movement**

```text
!
```

This sends a feed-hold command.

**6. Resume Machine Movement**

```text
~
```

This resumes a feed hold.

**7. Reset GRBL**

```text
Ctrl + X
```

This resets the controller. It is not the same as an emergency stop.

---

## 📂 7. Load a G-code File into UGS

After creating your drawing in Inkscape and exporting it into a compatible G-code format, you can load it into UGS.

### Step 1: Open Your G-code File

1. Launch UGS.
2. Connect your Arduino.
3. Open the G-code file loading option.
4. Select your exported `.gcode` or `.nc` file.
5. Wait for the file to load.

### Step 2: Preview the Drawing

UGS provides a G-code visualizer.

Use it to check:

- Drawing dimensions.
- X-axis movement.
- Y-axis movement.
- Starting position.
- Overall drawing path.
- Unexpected movements.

Make sure the design fits inside your CNC Plotter's working area.

### Step 3: Prepare the Machine

Before executing the file:

1. Secure the paper.
2. Install the pen.
3. Check the pen height.
4. Verify the machine origin.
5. Check the motor connections.
6. Verify the machine travel limits.
7. Make sure the correct firmware and G-code format are being used.

---

## ▶️ 8. Run Your First CNC Drawing

Once everything is ready:

1. Connect the Arduino to UGS.
2. Load the G-code file.
3. Preview the drawing.
4. Confirm the starting position.
5. Make sure the pen-up and pen-down commands are compatible with your controller.
6. Click **Send** or **Start Job**.
7. Monitor the machine while it performs the drawing.

The Arduino receives the G-code instructions and controls the CNC Shield and stepper motor drivers.

The stepper motors then move the pen according to the drawing instructions.

**Congratulations! Your CNC Plotter is now ready to draw using UGS.**

---

## ⏸️ 9. Pause, Resume and Stop Operations

UGS allows you to control the running job.

| Operation | Command / Control |
|---|---|
| Start drawing | Start / Send Job |
| Pause motion | Feed Hold (`!`) |
| Resume motion | Cycle Start (`~`) |
| Check status | `?` |
| Reset controller | `Ctrl + X` |

**Important:**

- Feed Hold is intended to pause motion, not to guarantee that the pen is lifted.
- Resetting GRBL can interrupt the current job.
- A controller reset does not necessarily restore the previous drawing position.
- For a real emergency, use a properly installed hardware emergency stop or disconnect the machine's power safely.

Do not disconnect the USB cable while a drawing job is running.

---

## 🛠️ 10. Troubleshooting

### Problem 1: Arduino COM Port Not Showing

**Possible causes:**
- USB cable is charge-only.
- USB driver is missing.
- Arduino is not connected properly.

**Solution:**
- Try another USB data cable.
- Check Device Manager.
- Install the appropriate USB-to-serial driver.

### Problem 2: UGS Cannot Connect

**Possible causes:**
- Wrong COM port.
- Incorrect baud rate.
- Another application is using the serial port.
- GRBL firmware is not installed.

**Solution:**
- Close Arduino Serial Monitor.
- Select the correct COM port.
- Set the baud rate to 115200 for the documented setup.
- Restart UGS and reconnect.

### Problem 3: Motors Are Not Moving

**Possible causes:**
- Motor power supply is disconnected.
- A4988 drivers are incorrectly installed.
- Motor wiring is incorrect.
- GRBL settings are incorrect.

**Solution:**
- Check motor power.
- Check driver orientation.
- Verify motor wiring.
- Test each axis individually.

### Problem 4: CNC Machine Moves in the Wrong Direction

**Possible causes:**
- Incorrect motor wiring.
- Incorrect GRBL direction settings.

**Solution:**
- Check the motor wiring.
- Verify the direction configuration.
- Test movement using small jog distances.

### Problem 5: Pen Is Not Moving Up and Down

**Possible causes:**
- Servo wiring issue.
- Incorrect servo configuration.
- Incompatible G-code commands.
- Incorrect firmware.

**Solution:**
- Check the servo power supply and signal connection.
- Verify pen-up and pen-down commands.
- Check whether the installed GRBL firmware supports the servo mechanism.

### Problem 6: Drawing Is Not Accurate

**Possible causes:**
- Incorrect steps-per-mm settings.
- Incorrect drawing scale.
- Mechanical looseness.
- Incorrect motor calibration.

**Solution:**
- Inspect the mechanical assembly.
- Check the `$100`, `$101` and `$102` settings.
- Calibrate the X and Y axes.
- Test with a simple square.

---

## ⚠️ 11. Safety Precautions

Before operating the CNC Plotter:

- Check all electrical connections.
- Verify the external power supply voltage.
- Ensure the motor drivers are installed correctly.
- Keep hands away from moving parts.
- Never exceed the machine's physical travel limits.
- Always test a small drawing first.
- Never leave the machine unattended during operation.
- Disconnect power before modifying hardware connections.

**Remember:** UGS sends instructions to your machine. Incorrect G-code or machine configuration can cause unexpected movement.

---

## 🎥 12. Video Tutorials and Learning Resources

The following tutorials can help beginners understand UGS installation, GRBL configuration and CNC operation.

### Video 1 – Universal G-code Sender Beginner Tutorial

[Watch on YouTube](https://www.youtube.com/watch?v=tTeBnW-szDc)

Covers:
- UGS installation.
- Connecting a CNC machine.
- Loading G-code.
- Running a CNC job.
- Monitoring machine movement.

### Video 2 – GRBL with Arduino CNC Shield

[Watch on YouTube](https://www.youtube.com/watch?v=Xlkmso01vUk)

Covers:
- Arduino CNC Shield overview.
- Installing GRBL.
- Motor connections.
- UGS installation.
- Connecting and controlling the CNC machine.

### Video 3 – Our CNC Plotter Project Setup

[Watch our project tutorial](https://youtu.be/I4omT2L9aI8)

Refer to this video for the actual software setup and working process demonstrated for our CNC Plotter project.

### Additional Resources

| Resource | Link |
|---|---|
| UGS Official Website | https://universalgcodesender.com/ |
| UGS GitHub | https://github.com/winder/Universal-G-Code-Sender |
| UGS Releases | https://github.com/winder/Universal-G-Code-Sender/releases |
| GRBL Firmware | https://github.com/gnea/grbl |
| Arduino IDE | https://www.arduino.cc/en/software/ |

---

## ✅ 13. Complete CNC Plotter Software Workflow

The complete software workflow for this project is:

```text
1. INKSCAPE
   Create or import a drawing--------
          |                          |  I
          v                          |  N
2. VECTOR CONVERSION                 |  K
   Convert the design into paths     |- S
          |                          |  C
          v                          |  A
3. G-CODE GENERATION                 |  P
   Export machine-compatible G-code -|  E
          |
          v
4. UNIVERSAL G-CODE SENDER
   Load and preview the G-code
          |
          v
5. ARDUINO + GRBL
   Receive and interpret instructions
          |
          v
6. CNC SHIELD + MOTOR DRIVERS
   Control stepper motors
          |
          v
7. CNC PLOTTER
   Draw the selected design
```

---

### 🎯 Final Result

By completing this setup, you will be able to:

- Connect your CNC Plotter to a computer.
- Manually control machine movement.
- Load and execute G-code files.
- Monitor CNC operations.
- Troubleshoot basic connection and movement problems.
- Create automated drawings using Inkscape and UGS.

**Happy Making! ⚡**

*Documentation for the CNC Plotter and Writer Project.*