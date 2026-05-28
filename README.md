# Mobile Control Car with ESP32

A web-based Bluetooth-controlled car project using ESP32 microcontroller, L298N motor driver, and camera integration.

## 🚗 Features

- ✅ **Web-based Control Interface** - Control via any Bluetooth-enabled device
- ✅ **4 DC Motors** - Dual motor control for all-terrain movement
- ✅ **Speed Control** - Variable speed adjustment (0-255 PWM)
- ✅ **Camera Feed** - Real-time video streaming from ESP32-CAM
- ✅ **Directional Control** - Forward, Backward, Left, Right, Stop
- ✅ **Power Management** - Boost converter integration for stable power delivery
- ✅ **Responsive UI** - Mobile-friendly web interface

## 🛠️ Hardware Components

### Electronics
- **Microcontroller**: ESP32 (with integrated WiFi/Bluetooth)
- **Camera**: ESP32-CAM or OV2640 camera module
- **Motor Driver**: L298N dual H-bridge
- **Motors**: 4x DC motors (6V-12V, ~300 RPM recommended)
- **Power Boost Converter**: 5V to 12V step-up converter
- **Battery**: Lithium-ion pack (7.4V 2S or 11.1V 3S recommended)
- **Additional**: Jumper wires, resistors, capacitors, USB cable for programming

### Mechanical
- **Chassis**: 4WD or 2WD car frame
- **Wheels**: 4x wheels (65-70mm diameter)
- **Casters**: Optional rear caster wheel for balance

## 📋 Pin Configuration

### Motor Control (L298N Connections)
```
Motor 1 (Front-Left):
  - IN1: GPIO 12
  - IN2: GPIO 13
  - PWM: GPIO 14

Motor 2 (Front-Right):
  - IN3: GPIO 15
  - IN4: GPIO 2
  - PWM: GPIO 4

Motor 3 (Rear-Left):
  - IN5: GPIO 16
  - IN6: GPIO 17
  - PWM: GPIO 5

Motor 4 (Rear-Right):
  - IN7: GPIO 18
  - IN8: GPIO 19
  - PWM: GPIO 25

Common:
  - GND: GND
  - +12V: From boost converter
```

### Camera (UART)
```
ESP32-CAM UART connections:
  - TX: GPIO 1
  - RX: GPIO 3
```

### Bluetooth
- Built-in ESP32 Bluetooth module (no additional pins needed)

## 🔧 Installation

### 1. Arduino IDE Setup
1. Install ESP32 board support
2. Install required libraries:
   - `WiFi.h` (built-in)
   - `BluetoothSerial.h` (built-in)
   - `esp_camera.h` (built-in for CAM module)

### 2. Upload Firmware
1. Navigate to `/firmware` folder
2. Open `car_control_firmware.ino` in Arduino IDE
3. Select board: "ESP32 Dev Module"
4. Configure upload settings
5. Upload to ESP32

### 3. Web Interface Setup
1. Copy files from `/web` folder to a web server or open locally
2. Update Bluetooth MAC address in `index.html`
3. Open in browser (Chrome/Firefox recommended)

## 🎮 Web Interface Controls

- **Arrow Keys / On-screen buttons**: Movement control
- **Speed Slider**: Adjust motor speed (0-255)
- **Boost Button**: Full speed temporary boost
- **Camera Feed**: Live video stream (if camera enabled)
- **Connection Status**: Shows Bluetooth connection state

## 📱 Mobile Browser Support

- ✅ Chrome/Chromium (Android, iOS)
- ✅ Firefox
- ⚠️ Safari (may require permissions for Bluetooth)

## 🔌 Power Management

### Boost Converter Configuration
- Input: Battery voltage (7.4V - 11.1V)
- Output: 12V for motors
- Feedback: Connected to ESP32 ADC for monitoring

### Battery Calculation
- Motors: ~2A per motor (8A total max)
- ESP32: ~500mA
- Camera: ~200mA
- Total: ~9A peak (recommend 2000-3000mAh battery)

## 🚀 Getting Started

1. **Assemble hardware** according to pin configuration
2. **Upload firmware** to ESP32
3. **Configure web interface** with Bluetooth MAC
4. **Power on** the car (battery connected)
5. **Connect** from web browser via Bluetooth
6. **Control** using web interface

## 📁 Project Structure

```
MC-car-module-/
├── firmware/
│   ├── car_control_firmware.ino
│   └── motor_control.h
├── web/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── hardware/
│   ├── circuit_diagram.txt
│   └── motor_specs.txt
├── docs/
│   ├── WIRING_GUIDE.md
│   ├── TROUBLESHOOTING.md
│   └── CALIBRATION.md
└── README.md
```

## ⚠️ Safety Precautions

- ✅ Always disconnect battery when not in use
- ✅ Test motor directions before full operation
- ✅ Ensure proper ventilation for boost converter
- ✅ Keep fingers away from moving motors
- ✅ Use proper charging equipment for batteries

## 🐛 Troubleshooting

See [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) for common issues and solutions.

## 📞 Support

For issues, questions, or suggestions, create an issue in the GitHub repository.

## 📄 License

Open source project - feel free to modify and share!

---

**Last Updated**: May 28, 2026
