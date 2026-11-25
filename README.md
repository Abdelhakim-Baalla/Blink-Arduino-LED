# Arduino Blink Sketch

[Programme de clignotement](https://github.com/Abdelhakim-Baalla/Blink-Arduino-LED/blob/main/Blink-Arduino-LED.ino)

![Arduino](https://img.shields.io/badge/Arduino-Uno_R3-blue)

A simple "Hello World" project for Arduino that blinks the built-in LED (Pin 13) with a custom timing pattern: **1 second ON, 0.5 seconds OFF**.

## 📁 Repository Structure
```
.
├── Blink-Arduino-LED.ino          # Main Arduino sketch
└── README.md
```

## 🔧 Hardware Required
- Arduino Board (Uno, Nano, Mega, etc.)
- USB Cable (Type A to B for Uno, Micro USB for Nano, etc.)

*No external components are required—this uses the onboard LED connected to Pin 13.*

### Optional External LED
If you want to connect an external LED:
- 1x LED (any color)
- 1x 220Ω Resistor
- 2x Jumper Wires

**Wiring Diagram (External LED):**
- Anode (long leg) -> 220Ω Resistor -> Digital Pin 13
- Cathode (short leg) -> GND

## 🚀 Getting Started

1. **Download & Install the Arduino IDE**  
   [https://www.arduino.cc/en/software](https://www.arduino.cc/en/software)

2. **Clone or Download this Repository**
   ```bash
   git clone https://github.com/Abdelhakim-Baalla/Blink-Arduino-LED
   ```

3. **Open the Sketch**
   - Launch Arduino IDE.
   - Go to `File` > `Open` and select `Blink-Arduino-LED.ino`.

4. **Select Your Board & Port**
   - `Tools` > `Board` > Select your Arduino model (e.g., "Arduino Uno").
   - `Tools` > `Port` > Select the COM port your board is connected to.

5. **Upload the Code**
   - Click the **Upload** button (right arrow icon).

6. **Watch the Magic**
   - The small LED near Pin 13 should start blinking.

## 📝 Code Explanation

```cpp
int LED = 13;

void setup() {
  pinMode(LED, OUTPUT);   // Set pin 13 as an output
}

void loop() {
  digitalWrite(LED, HIGH); // Turn LED ON (5V)
  delay(1000);             // Wait 1 second
  digitalWrite(LED, LOW);  // Turn LED OFF (0V)
  delay(500);              // Wait 0.5 seconds
}
```

- **`setup()`** runs once when the board powers on or resets.
- **`loop()`** repeats forever, creating the blinking pattern.

## 🔄 Variations to Try
Modify the `delay()` values to change the pattern:
- `delay(100); delay(100);` → Fast strobing
- `delay(2000); delay(200);` → Long on, short off

## 📚 Learning Resources
- [Arduino Official Tutorial: Blink](https://www.arduino.cc/en/Tutorial/BuiltInExamples/Blink)
- [Arduino Language Reference](https://www.arduino.cc/reference/en/)

## 📄 License
This project is open source and available under the [MIT License](LICENSE). Feel free to use it as a starting point for your own projects.

---
*Created as part of my Arduino learning journey.*