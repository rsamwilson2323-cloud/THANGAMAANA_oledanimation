# 💖 THANGAMAANA — OLED Animation

<p align="center">
  <b>A Monochrome OLED Animation Project Using Arduino</b>
</p>

<p align="center">
  An animated pixel-art display powered by Arduino and a 128×64 SSD1306 OLED screen.
</p>

---

## 📌 Project Overview

**THANGAMAANA OLED Animation** is an Arduino-based display project that brings a custom bitmap animation to life using a compact monochrome OLED display.

The project uses an SSD1306 OLED module and pre-generated bitmap frames stored in program memory (PROGMEM). Arduino continuously renders these frames to create a smooth animation effect.

Designed for embedded systems enthusiasts, electronics hobbyists, and Arduino learners, this project demonstrates how graphical animations can be implemented on small hardware with limited memory resources.

## ✨ Features

- 🖥️ **128×64 OLED Display:** Uses an SSD1306 monochrome OLED screen.
- 🎞️ **200 Animation Frames:** Contains 200 individual bitmap frames.
- ⚡ **Smooth Playback:** Approximately 149 ms frame interval.
- 🔌 **I2C Communication:** Uses the I2C interface for display communication.
- 💾 **PROGMEM Storage:** Stores bitmap data in program memory.
- 🔄 **Continuous Animation:** Automatically loops through all animation frames.
- 🎨 **Monochrome Graphics:** Displays pixel-based black-and-white graphics.
- 🛠️ **Arduino-Based:** Simple hardware setup and straightforward programming.

## 🧰 Hardware Requirements

| Component | Quantity |
|---|---:|
| Arduino Board | 1 |
| 0.96-inch OLED Display (SSD1306, 128×64) | 1 |
| Jumper Wires | As required |
| USB Cable | 1 |

## 🔗 Circuit Connections

The OLED display communicates with Arduino using the I2C protocol.

| OLED Pin | Arduino Connection |
|---|---|
| VCC | 5V or supported supply voltage |
| GND | GND |
| SDA | SDA |
| SCL | SCL |

**Note:** SDA and SCL pin locations depend on the Arduino board being used. Check your board's pinout before connecting.

## 📷 Circuit Diagram

The circuit diagram is included in this repository.

![THANGAMAANA OLED Animation Circuit](circuit.png)

## 📚 Software Requirements

- Arduino IDE
- Arduino-compatible development board
- USB connection for uploading the program

### Required Arduino Libraries

Install the following libraries through Arduino IDE Library Manager:

1. **Adafruit GFX Library**
2. **Adafruit SSD1306 Library**

The following standard library is also used:

- Wire.h

## 🚀 Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/rsamwilson2323-cloud/THANGAMAANA_oledanimation.git
```

### Step 2: Open the Project

Navigate to the downloaded folder and open:

```text
THANGAMAANA_oledanimation.ino
```

using Arduino IDE.

### Step 3: Install Dependencies

Open Arduino IDE:

1. Go to **Sketch → Include Library → Manage Libraries**.
2. Search for `Adafruit GFX Library`.
3. Install the library.
4. Search for `Adafruit SSD1306`.
5. Install the library.

### Step 4: Connect the Hardware

Connect the SSD1306 OLED display to the Arduino using the I2C connections described above.

### Step 5: Configure Arduino IDE

1. Select your Arduino board.
2. Select the correct COM port.
3. Verify the sketch.

### Step 6: Upload the Code

Click **Upload** in Arduino IDE.

Once uploaded successfully, the OLED display will initialize and start playing the animation continuously.

## ⚙️ Technical Implementation

The project is implemented using the following techniques:

| Technique | Purpose |
|---|---|
| Arduino C++ | Main application logic |
| I2C Protocol | OLED communication |
| Bitmap Graphics | Frame-based animation |
| PROGMEM | Memory-efficient frame storage |
| Adafruit GFX | Graphics rendering |
| Adafruit SSD1306 | OLED display control |
| millis() | Non-blocking animation timing |

### Animation Logic

1. Initialize the OLED display.
2. Load the bitmap frame references.
3. Track the current animation frame.
4. Render the current frame on the OLED.
5. Wait for the configured frame interval using `millis()`.
6. Move to the next frame.
7. Restart from the first frame after reaching the final frame.

## 📁 Repository Structure

```text
THANGAMAANA_oledanimation/
│
├── THANGAMAANA_oledanimation.ino
│
├── circuit.png
│
├── LICENSE
│
└── README.md
```

## 🎯 Applications

- Arduino-based creative electronics projects
- OLED display animation experiments
- Embedded graphics programming
- Pixel-art animation demonstrations
- DIY electronics and hardware projects
- Learning bitmap rendering and display communication

## 🔮 Future Improvements

- Add multiple animation sequences.
- Implement animation speed controls.
- Add button-based animation switching.
- Support additional OLED display sizes.
- Create customizable bitmap animations.
- Optimize frame storage and playback performance.

## 👨‍💻 Author

**Sam Wilson**

AI/ML Student | Developer | Electronics & Embedded Systems Enthusiast

GitHub: [@rsamwilson2323-cloud](https://github.com/rsamwilson2323-cloud)

## 🙌 Credits

The bitmap animation data includes attribution in the source code to:

- **Ashish (ashish_y_794)**
- [OLED Animation Maker](https://www.oledanimationmaker.com/)

The Adafruit libraries are used for OLED graphics rendering and display communication.

## 📜 License

This project is distributed under the license included in this repository.

Please refer to the [LICENSE](LICENSE) file for the applicable terms.

---

<p align="center">
  <b>Built with Arduino ❤️ and creativity.</b>
</p>

<p align="center">
  ⭐ If you like this project, consider giving the repository a star!
</p>
