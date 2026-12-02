## 🎨 Inkscape + 4xiDraw Setup

This project uses **Inkscape** and the **4xiDraw Extension** to create vector drawings and control the CNC Plotter.

### 🚀 Why Inkscape and 4xiDraw?

Both tools play an important role in the CNC Plotter workflow.

| Software | Purpose |
|---|---|
| **Inkscape** | Create drawings, text, logos and vector designs. |
| **4xiDraw Extension** | Connect Inkscape with the CNC Plotter and control its drawing operations through GRBL. |

**How they work together:**

1. Create or import a design in Inkscape.
2. Convert the design into vector paths.
3. Open the 4xiDraw extension.
4. Configure the plotting settings.
5. Connect the CNC Plotter through USB.
6. Send the drawing instructions to the machine.

---

### 📥 1. Download Inkscape

Inkscape is a free and open-source vector graphics editor.

**Official Website:** https://inkscape.org/

**Download:** https://inkscape.org/release/

**Recommended setup for this project:**

- Operating System: Windows 10/11
- Architecture: 64-bit
- Software: Inkscape 1.1 for the documented 4xiDraw compatibility path.

**Installation Steps:**

1. Open the Inkscape download website.
2. Select Windows and download the compatible installer.
3. Run the installer.
4. Complete the installation.
5. Launch Inkscape.

> ⚠️ Compatibility Note: The original 4xiDraw extension documents support for Inkscape 1.0.1. The MaxRev modified fork documents compatibility with Inkscape 1.1. Do not assume the latest Inkscape release will work with every legacy extension.

### 📦 2. Download the 4xiDraw Extension

4xiDraw is an Inkscape extension used to control a compatible CNC drawing machine.

**GitHub Repository:**

https://github.com/MaxRev-Dev/4xidraw

**Original Repository:**

https://github.com/bullestock/4xidraw

**Installation Steps:**

1. Open the 4xiDraw GitHub repository.
2. Click the green **Code** button.
3. Select **Download ZIP**.
4. Extract the downloaded ZIP file.
5. Open the extracted folder.
6. Locate the folder named `inkscape driver`.

### ⚙️ 3. Install the 4xiDraw Extension

1. Open Inkscape.
2. Navigate to **Edit → Preferences → System**.
3. Find the **User extensions** directory.
4. Open that directory in File Explorer.
5. Copy the extension files from the extracted `inkscape driver` folder into the User extensions directory.
6. Keep the extension files directly inside the directory rather than nesting them in another folder.
7. Close and restart Inkscape.

**Required supporting dependencies:**

- Python `lxml`
- PySerial
- Plotink helper routines
- Required EggBot helper files

Follow the dependency instructions in the selected 4xiDraw repository. These are legacy extensions, so Python and Inkscape compatibility must be checked before installing dependencies.

### 🔍 4. Verify the Installation

After restarting Inkscape:

1. Open the **Extensions** menu.
2. Look for the **4xiDraw** menu.
3. Open the 4xiDraw Control extension.
4. Check that its settings and controls are displayed.

If the extension is missing, check the extension directory, dependencies and Inkscape version.

### 🖌️ 5. Prepare Your First Drawing

1. Open a new document in Inkscape.
2. Set the page dimensions according to your CNC Plotter's working area.
3. Create a drawing or import an image.
4. Use **Path → Trace Bitmap** to convert suitable raster images into vector paths.
5. Remove the original image if necessary.
6. Select text and use **Path → Object to Path**.
7. Check that all drawing paths fit within the machine's working area.

### 🔌 6. Connect and Test the CNC Plotter

1. Connect the Arduino controller to your computer using a USB data cable.
2. Check the correct COM port.
3. Open the 4xiDraw Control extension.
4. Configure the machine and pen settings.
5. Check the X-axis and Y-axis movement.
6. Test pen-up and pen-down operations.
7. Run a small test drawing before executing a complete design.

> ⚠️ Important: The GRBL settings, servo positions, drawing dimensions and movement speeds must match your actual CNC hardware. Never copy configuration values blindly from another machine.

---

### 🛠️ Useful Software & Resources

| Resource | Link |
|---|---|
| Inkscape Website | https://inkscape.org/ |
| Inkscape Download | https://inkscape.org/release/ |
| 4xiDraw Extension | https://github.com/MaxRev-Dev/4xidraw |
| Original 4xiDraw | https://github.com/bullestock/4xidraw |
| Plotink Dependencies | https://github.com/evil-mad/plotink |
| EggBot Extensions | https://github.com/evil-mad/eggbot |
| Arduino IDE | https://www.arduino.cc/en/software/ |

---

### 📺 Project Setup Tutorial

For a practical demonstration of the CNC Plotter and its software setup, watch the following tutorial:

▶️ **YouTube:** https://youtu.be/I4omT2L9aI8

---

### ✅ Final Workflow

**Inkscape → 4xiDraw Extension → GRBL Controller → CNC Plotter → Drawing Output**

Once the software is installed and configured correctly, you can create vector designs and use your CNC Plotter to draw them automatically.

**Happy Plotting! ⚡**

*Part of the CNC Plotter and Writer Project.*