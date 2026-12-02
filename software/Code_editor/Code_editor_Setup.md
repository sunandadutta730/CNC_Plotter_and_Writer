# 🔧 Arduino IDE + GRBL Firmware + CNC Shield V3 Setup Guide

Welcome to the Arduino and GRBL setup guide for the **CNC Plotter and Writer Project**!

This documentation explains how to install Arduino IDE, download GRBL firmware, upload it to Arduino UNO, configure the CNC Shield V3, install stepper motor drivers and connect the machine to Universal G-code Sender (UGS).

The guide is designed for beginners and follows a step-by-step installation process.

---

## 📌 1. Understanding the Hardware and Software

Before starting, understand the role of each component.

| Component | Purpose |
|---|---|
| Arduino UNO | Main microcontroller that runs GRBL firmware |
| CNC Shield V3 | Connects the Arduino to stepper drivers and machine components |
| A4988 Driver | Controls the stepper motors |
| NEMA 17 Motor | Moves the CNC machine along its axes |
| GRBL Firmware | Interprets G-code and controls machine movement |
| Arduino IDE | Used to install and upload GRBL firmware |
| UGS | Sends G-code instructions to the CNC machine |

### How everything works together

```text
       COMPUTER
           |
           v
      ARDUINO IDE
           |
           v
      GRBL FIRMWARE
           |
           v
       ARDUINO UNO
           |
           v
       CNC SHIELD V3
           |
      +----+----+
      |    |    |
      v    v    v
     X     Y    Z
   DRIVER DRIVER DRIVER
      |    |    |
      v    v    v
   STEPPER MOTORS
           |
           v
       CNC MACHINE
```

UGS communicates with the Arduino through USB and sends G-code after GRBL has been installed.

---

## 📥 2. Download and Install Arduino IDE

Arduino IDE is the software used to program Arduino boards.

In this project, it is used to upload GRBL firmware to the Arduino UNO.

### Official Download Links

**Arduino Official Website:**

https://www.arduino.cc/

**Arduino IDE Download:**

https://www.arduino.cc/en/software

**Recommended Version:**

Arduino IDE 2.x for Windows 64-bit.

### Installation Steps

1. Visit the official Arduino website.
2. Open the Software download page.
3. Select Windows 64-bit.
4. Download the Arduino IDE installer.
5. Run the downloaded installer.
6. Follow the installation instructions.
7. Open Arduino IDE.

After installation, connect your Arduino UNO to the computer using a USB data cable.

---

## 📦 3. Download GRBL Firmware

### What is GRBL?

GRBL is open-source CNC controller firmware designed for compatible Arduino boards.

It converts G-code commands into electrical signals that control stepper motors.

GRBL is responsible for:

- Interpreting G-code commands.
- Controlling X, Y and Z axes.
- Managing stepper motor movement.
- Controlling movement speed and acceleration.
- Managing machine coordinates.
- Communicating with G-code sender software.

### Official GRBL GitHub Repository

https://github.com/gnea/grbl

### Download GRBL

1. Open the official GRBL GitHub repository.
2. Click the green **Code** button.
3. Select **Download ZIP**.
4. Extract the downloaded ZIP file.
5. Open the extracted folder.
6. Locate the folder named `grbl`.

**Important:** Copy the actual `grbl` source folder, not the entire outer downloaded repository folder.

---

## 📂 4. Install GRBL Library in Arduino IDE

After downloading GRBL, you need to add it to Arduino IDE.

### Step 1: Find the Arduino Sketchbook Location

1. Open Arduino IDE.
2. Navigate to **File → Preferences**.
3. Find the setting called **Sketchbook location**.
4. Note the folder path.

For example:

```text
Documents/
    Arduino/
        libraries/
```

### Step 2: Copy the GRBL Folder

1. Open the extracted GRBL download.
2. Locate the inner `grbl` folder.
3. Copy this folder.
4. Open your Arduino sketchbook directory.
5. Open the `libraries` folder.
6. Paste the `grbl` folder inside it.

Your folder structure should look like this:

```text
Documents/
│
└── Arduino/
    │
    └── libraries/
        │
        └── grbl/
            │
            ├── examples/
            │
            ├── grbl.h
            │
            ├── config.h
            │
            ├── defaults.h
            │
            └── Other GRBL Files
```

**Important:** Make sure the `grbl` folder is directly inside `libraries`. Avoid accidentally creating `libraries/grbl/grbl/`.

### Step 3: Restart Arduino IDE

Close Arduino IDE and open it again.

This allows the IDE to detect the newly installed GRBL library.

---

## ⚙️ 5. Upload GRBL Firmware to Arduino UNO

Now you are ready to upload GRBL firmware.

### Step 1: Connect Arduino UNO

1. Connect Arduino UNO to your computer using a USB data cable.
2. Open Arduino IDE.
3. Wait for Windows to recognize the board.

### Step 2: Select the Arduino Board

Navigate to:

**Tools → Board → Arduino AVR Boards → Arduino Uno**

If the Arduino AVR Boards package is not installed, install it through Boards Manager.

### Step 3: Select the COM Port

Navigate to:

**Tools → Port**

Select the COM port associated with your Arduino UNO.

Example:

```text
COM3 - Arduino Uno
```

Your COM port may be different.

### Step 4: Open the GRBL Upload Example

Navigate to:

**File → Examples → grbl → grblUpload**

A new Arduino sketch will open.

The example contains:

```cpp
#include <grbl.h>

// Do not alter this file!
```

Do not modify the standard `grblUpload` example.

### Step 5: Upload the Firmware

1. Check that Arduino UNO is selected.
2. Check that the correct COM port is selected.
3. Click the **Upload** button.
4. Wait for the compilation and uploading process.
5. Check the output window.

If successful, you should see:

```text
Done uploading.
```

<details>
<summary>Important firmware compatibility note</summary>

The standard GRBL firmware officially targets ATmega328P-based boards such as Arduino UNO.

If you use a customized GRBL version, make sure it is compatible with your CNC Shield and controller configuration.

</details>

---

## 🔌 6. Install CNC Shield V3 on Arduino UNO

The CNC Shield V3 is mounted directly on top of the Arduino UNO.

It provides connections for stepper motors, drivers, limit switches and external motor power.

### Required Hardware

- Arduino UNO
- CNC Shield V3
- A4988 stepper motor drivers
- NEMA 17 stepper motors
- External motor power supply
- Jumper caps for microstepping

### Step 1: Mount the CNC Shield

1. Disconnect all power.
2. Align the CNC Shield V3 with the Arduino UNO headers.
3. Carefully place the shield on top of the Arduino.
4. Check that all pins are correctly aligned.

### Step 2: Install A4988 Drivers

The A4988 drivers control the stepper motors.

Install them into the X, Y and Z driver sockets.

**Important:**

- Check the driver orientation before installation.
- Match the enable and motor power pins with the shield markings.
- Never insert or remove drivers while the board is powered.
- Install suitable heatsinks.
- Set the driver current limit according to your motor and driver specifications.

### Step 3: Connect Stepper Motors

Connect the stepper motors to the corresponding terminals:

| Motor | CNC Shield Connection |
|---|---|
| X-axis Motor | X |
| Y-axis Motor | Y |
| Z-axis Motor | Z |

Check the motor coil pairs before connecting.

Incorrect coil connections may cause vibration or prevent the motor from rotating.

### Step 4: Connect External Power

Connect the external motor power supply to the CNC Shield's power input.

Check the polarity carefully.

Use a supply voltage supported by your particular CNC Shield and stepper drivers.

Never connect or disconnect motor wiring while the drivers are powered.

---

## 🔧 7. Configure Microstepping and Motor Drivers

The A4988 driver supports different microstepping modes.

The jumper configuration determines the microstepping resolution.

| MS1 | MS2 | MS3 | Resolution |
|---|---|---|---|
| LOW | LOW | LOW | Full step |
| HIGH | LOW | LOW | Half step |
| LOW | HIGH | LOW | Quarter step |
| HIGH | HIGH | LOW | 1/8 step |
| HIGH | HIGH | HIGH | 1/16 step |

For example, 1/16 microstepping means that each full motor step is divided into 16 smaller steps.

**Important:** The number of steps per millimetre must match the actual mechanical configuration and microstepping setting.

Do not copy another machine's calibration values without testing.

---

## ⚙️ 8. Understanding GRBL Settings

After uploading GRBL, you can configure the CNC machine through a G-code sender such as UGS.

Some important GRBL settings are:

| Setting | Function |
|---|---|
| `$0` | Step pulse time |
| `$1` | Step idle delay |
| `$2` | Step port invert mask |
| `$3` | Direction port invert mask |
| `$10` | Status report mask |
| `$20` | Soft limits |
| `$21` | Hard limits |
| `$22` | Homing cycle |
| `$24` | Homing feed rate |
| `$25` | Homing seek rate |
| `$27` | Homing pull-off |
| `$100` | X-axis steps/mm |
| `$101` | Y-axis steps/mm |
| `$102` | Z-axis steps/mm |
| `$110` | X-axis maximum rate |
| `$111` | Y-axis maximum rate |
| `$112` | Z-axis maximum rate |

### View All GRBL Settings

Open UGS and connect your Arduino.

Enter:

```text
$$
```

The controller will display the current GRBL configuration.

### Important Calibration Settings

For this project, pay particular attention to:

- X-axis steps/mm
- Y-axis steps/mm
- Motor direction
- Maximum movement speed
- Acceleration
- Homing configuration

**Note:** Configure these values according to your actual motor, pulley or lead screw, microstepping and mechanical dimensions.

Do not enable homing or hard limits until the switches are installed and their wiring and direction have been tested.

---

## 🔗 9. Connect Arduino UNO to UGS

After successfully uploading GRBL, connect the Arduino to Universal G-code Sender.

### Download UGS

Official Website:

https://universalgcodesender.com/

GitHub Releases:

https://github.com/winder/Universal-G-Code-Sender/releases

### Connection Steps

1. Open UGS.
2. Connect Arduino UNO using USB.
3. Select the correct COM port.
4. Select GRBL as the controller.
5. Set the baud rate to `115200`.
6. Click Connect.

If the connection is successful, you should receive a GRBL startup message.

Example:

```text
Grbl 1.1h ['$' for help]
```

The exact version depends on the firmware you uploaded.

### Test the Connection

Open the UGS command console and enter:

```text
$$
```

If GRBL returns its settings, the communication is working.

You can now use UGS to:

- Jog the X and Y axes.
- Monitor machine status.
- Configure GRBL settings.
- Load G-code files.
- Execute CNC drawing operations.

---

## 🖊️ 10. Special Note: Servo-Based Pen Control

Our CNC Plotter uses a pen-lifting mechanism.

Depending on the machine configuration, the pen may be controlled by an SG92R servo motor.

**Important:** Standard GRBL firmware does not automatically provide a universal hobby-servo pen-lift interface through the CNC Shield's Z-axis stepper output.

For servo-based pen control, you may need:

- Compatible customized firmware.
- A suitable servo signal connection.
- Correct pen-up and pen-down G-code commands.
- Compatible Inkscape G-code export settings.

The reference project documentation uses M3 and M5 for pen-up and pen-down operations, respectively, with a configured servo angle.

Do not assume these commands will operate a servo on an unmodified GRBL installation. Verify the firmware's command mapping and electrical connections first.

---

## 🧪 11. Test the CNC Machine

After completing the installation, perform a basic test.

### Test 1: Check GRBL Communication

Enter:

```text
$I
```

This displays firmware information.

### Test 2: Check GRBL Settings

Enter:

```text
$$
```

### Test 3: Check Machine Status

Enter:

```text
?
```

### Test 4: Test X-axis and Y-axis

Use the UGS Jog controls.

Start with a small movement distance.

Verify:

- X-axis moves in the correct direction.
- Y-axis moves in the correct direction.
- Motors do not vibrate excessively.
- Mechanical movement is smooth.

### Test 5: Test Pen Movement

Check the pen-up and pen-down operations using the compatible firmware and controller configuration.

### Test 6: Run a Small Drawing

Load a simple square or circle G-code file into UGS.

Check the drawing boundaries and execute the test while monitoring the machine.

---

## ⚠️ 12. Troubleshooting

### Problem 1: GRBL Library Not Appearing

**Possible reasons:**
- Incorrect folder structure.
- GRBL library copied to the wrong directory.
- Arduino IDE was not restarted.

**Solution:**
- Check the `libraries/grbl` directory.
- Confirm that `grbl.h` exists.
- Restart Arduino IDE.

### Problem 2: Compilation Error

**Possible reasons:**
- Incomplete GRBL download.
- Incorrect library installation.
- Duplicate or incompatible GRBL libraries.

**Solution:**
- Download GRBL again from its official repository.
- Remove duplicate library installations.
- Verify the correct `grbl` folder structure.
- Reopen `grblUpload`.

### Problem 3: Upload Failed

**Possible reasons:**
- Wrong board selected.
- Wrong COM port.
- USB driver issue.
- Another application is using the port.

**Solution:**
- Select Arduino UNO.
- Select the correct COM port.
- Close Serial Monitor and other serial applications.
- Try another USB data cable.

### Problem 4: GRBL Does Not Connect to UGS

**Possible reasons:**
- Incorrect baud rate.
- Incorrect serial port.
- GRBL firmware was not uploaded.
- Another program is using the COM port.

**Solution:**
- Use the correct COM port.
- Set baud rate to 115200 for the documented GRBL setup.
- Recheck the firmware upload.
- Restart UGS.

### Problem 5: Motors Only Vibrate

**Possible reasons:**
- Incorrect motor coil connections.
- Incorrect driver orientation.
- Incorrect driver current limit.
- Insufficient motor power.

**Solution:**
- Check motor coil pairs.
- Verify driver orientation.
- Adjust current limit according to the driver documentation.
- Check the power supply.

### Problem 6: Arduino UNO Is Not Recognized

**Possible reasons:**
- Missing USB-to-serial driver.
- Damaged USB cable.
- Incorrect USB connection.

**Solution:**
- Check Windows Device Manager.
- Install the appropriate driver for the board's USB interface.
- Try another USB port or data cable.

---

## 🎥 13. Video Tutorials and Learning Resources

Use the following resources to understand Arduino IDE installation, GRBL firmware uploading and CNC Shield configuration.

### Video 1 – Arduino IDE Installation

https://www.youtube.com/results?search_query=Arduino+IDE+2+installation+Windows+beginner

Learn how to:
- Download Arduino IDE.
- Install the software.
- Connect Arduino UNO.
- Select the correct board and COM port.

### Video 2 – GRBL Firmware Installation

https://www.youtube.com/results?search_query=GRBL+firmware+Arduino+UNO+installation+grblUpload

Learn how to:
- Download GRBL.
- Install the GRBL library.
- Open grblUpload.
- Upload firmware to Arduino UNO.

### Video 3 – CNC Shield V3 and A4988 Setup

https://www.youtube.com/results?search_query=Arduino+CNC+Shield+V3+A4988+GRBL+setup

Learn how to:
- Install the CNC Shield.
- Connect stepper drivers.
- Connect NEMA 17 motors.
- Configure microstepping.

### Video 4 – UGS with GRBL CNC Machine

https://www.youtube.com/results?search_query=Universal+Gcode+Sender+GRBL+Arduino+UNO+tutorial

Learn how to:
- Connect UGS.
- Configure the COM port.
- Set the baud rate.
- Load G-code.
- Control the CNC machine.

### Project Demonstration

**Our CNC Plotter Project:**

https://youtu.be/I4omT2L9aI8

Refer to this video for the actual project setup and software workflow.

---

## 🔗 14. Official Downloads and Resources

| Software / Resource | Official Link |
|---|---|
| Arduino Official Website | https://www.arduino.cc/ |
| Arduino IDE Download | https://www.arduino.cc/en/software |
| GRBL Firmware | https://github.com/gnea/grbl |
| GRBL Installation Guide | https://github.com/gnea/grbl/wiki/Compiling-Grbl |
| GRBL Configuration | https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration |
| GRBL Usage Guide | https://github.com/gnea/grbl/wiki/Using-Grbl |
| Universal G-code Sender | https://universalgcodesender.com/ |
| UGS GitHub | https://github.com/winder/Universal-G-Code-Sender |

---

## 📋 15. Complete Installation Checklist

Before operating the CNC Plotter, make sure all the following steps are completed.

- [ ] Arduino IDE downloaded and installed.
- [ ] GRBL firmware downloaded.
- [ ] GRBL library added to Arduino libraries.
- [ ] Arduino UNO selected.
- [ ] Correct COM port selected.
- [ ] `grblUpload` example opened.
- [ ] GRBL successfully uploaded.
- [ ] CNC Shield V3 installed.
- [ ] A4988 drivers installed correctly.
- [ ] Stepper motors connected.
- [ ] External motor power connected safely.
- [ ] UGS installed.
- [ ] UGS connected at the correct baud rate.
- [ ] X-axis and Y-axis tested.
- [ ] Pen control tested.
- [ ] Machine calibration completed.
- [ ] Test G-code executed successfully.

---

## 🎯 16. Final Working Process

The complete software and hardware process for this CNC Plotter is:

```text
ARDUINO IDE
     |
     v
INSTALL GRBL LIBRARY
     |
     v
OPEN grblUpload
     |
     v
UPLOAD GRBL TO ARDUINO UNO
     |
     v
INSTALL CNC SHIELD V3
     |
     v
CONNECT A4988 DRIVERS
     |
     v
CONNECT STEPPER MOTORS
     |
     v
CONNECT TO UGS
     |
     v
CONFIGURE GRBL SETTINGS
     |
     v
CALIBRATE CNC MACHINE
     |
     v
LOAD G-CODE FILE
     |
     v
RUN CNC PLOTTER
     |
     v
DRAWING COMPLETED!
```

### 🎉 Conclusion

Arduino IDE is used to upload GRBL firmware, while the CNC Shield distributes the controller signals to the motor drivers.

UGS provides the interface to communicate with the GRBL controller and execute G-code instructions.

Together, these components form the main control system of our Arduino-based CNC Plotter.

**Happy Building & Happy Making! ⚡**

*Documentation maintained as part of the CNC Plotter and Writer Project.*