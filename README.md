# ESP32 Smart Wearable Posture Monitor

A real-time posture detection system built with an **ESP32** and an **MPU6050** accelerometer. It calibrates to your upright posture with a button press and triggers an audible/visual alert if you slouch past a 15° angle for more than 3 seconds.

## Features
- **One-Button Calibration:** Captures 100 accelerometer samples to establish a normalized upright reference vector.
- **3D Tilt Detection:** Uses vector dot-product math to calculate angular deviation accurately regardless of mounting orientation.
- **Debounced Alerts:** Waits 3 seconds (`ALERT_DELAY`) before triggering the buzzer and LED to ignore brief movements.
- **Sensor Fault Detection:** Alerts with 3 short beeps if I2C communication with the MPU6050 drops.

## Hardware & Pinout

| Component | ESP32 Pin | Notes |
| :--- | :--- | :--- |
| **MPU6050 SDA** | GPIO 21 | I2C Data (`0x68`) |
| **MPU6050 SCL** | GPIO 22 | I2C Clock |
| **Buzzer** | GPIO 27 | 2 kHz tone alert (active-low idle) |
| **Push Button** | GPIO 32 | Configured with `INPUT_PULLUP` (wire other side to GND) |
| **Status LED** | GPIO 2 | Built-in ESP32 blue LED |

## Quick Start
1. Open `posture_monitor/posture_monitor.ino` in the **Arduino IDE**.
2. Select your ESP32 board under **Tools → Board**.
3. Upload the sketch and open the **Serial Monitor** at `115200` baud.
4. Wait for the startup beep, sit straight, and press the button on **GPIO 32** to calibrate.
   - **Blinking LED (slow):** Waiting for calibration.
   - **Blinking LED (fast):** Calibrating—stay still.
   - **Solid LED + 2 beeps:** Monitoring active.
   - **Flashing LED + intermittent beep:** Poor posture detected (greater than 15° for 3+ seconds).

## Configuration
Adjust sensitivity at the top of `posture_monitor.ino`:
```cpp
#define THRESHOLD 15.0    // Max allowed tilt angle in degrees
#define ALERT_DELAY 3000  // Slouch duration before alert (ms)
```
