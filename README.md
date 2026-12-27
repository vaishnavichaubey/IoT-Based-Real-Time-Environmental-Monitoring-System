# 🌍 IoT-Based Real-Time Environmental Monitoring System

An IoT-powered environmental monitoring solution that collects real-time sensor readings, displays them on an LCD, and provides remote monitoring through a web-based dashboard connected to Firebase Realtime Database.

![Project](https://img.shields.io/badge/Project-IoT%20Environmental%20Monitoring-blue)
![ESP32](https://img.shields.io/badge/Controller-ESP32-green)
![Firebase](https://img.shields.io/badge/Cloud-Firebase-orange)
![HTML](https://img.shields.io/badge/Frontend-HTML%2FCSS%2FJS-red)

## 📌 Overview

The IoT-Based Real-Time Environmental Monitoring System is designed to monitor indoor environmental conditions using multiple sensors and microcontrollers.

The system collects temperature, humidity, air-quality-related sensor readings, gas sensor readings, and sound sensor readings.

An Arduino UNO collects sensor data and displays it on a 16×2 LCD. The readings are transmitted to an ESP32 through serial communication. The ESP32 connects to Wi-Fi and sends the sensor values to Firebase Realtime Database.

A web-based dashboard retrieves the latest readings from Firebase and displays them through interactive sensor cards, graphs, alerts, and a live data log.

The system provides an accessible way to observe environmental changes through both local hardware and a remote browser-based interface.

## 🎯 Objectives

- Monitor multiple environmental parameters in real time.
- Measure temperature and humidity using a DHT11 sensor.
- Monitor air-quality-related and gas sensor readings.
- Monitor surrounding sound levels using a KY-038 sensor.
- Display sensor readings locally through an LCD.
- Transmit sensor data wirelessly using ESP32 and Firebase.
- Provide a responsive web dashboard for remote monitoring.
- Display graphical trends and threshold-based alerts.

## 🛠️ Components Used

### Hardware Components

| Component | Purpose |
|---|---|
| Arduino UNO | Collects sensor readings and controls the LCD |
| ESP32 | Wi-Fi connectivity and Firebase communication |
| DHT11 | Temperature and humidity measurement |
| MQ135 | Air-quality-related sensing |
| MQ2 | Smoke and combustible-gas sensing |
| MQ6 | LPG and butane-related gas sensing |
| KY-038 | Sound detection |
| 16×2 LCD with I2C | Local display of sensor readings |
| Breadboard and jumper wires | Circuit connections |
| Power supply | Powers the system |

### Software and Technologies

| Technology | Purpose |
|---|---|
| Arduino IDE | Microcontroller programming |
| Embedded C/C++ | Sensor reading and hardware control |
| HTML5 | Dashboard structure |
| CSS3 | Dashboard styling and responsive layout |
| JavaScript | Dashboard functionality and data processing |
| Firebase Realtime Database | Cloud-based sensor data storage |
| Chart.js | Interactive sensor graphs |
| Firebase JavaScript SDK | Reading real-time database updates |

## 🧠 System Architecture

The system follows a two-controller architecture.

```text
       ENVIRONMENTAL SENSORS
                |
                v
           ARDUINO UNO
                |
          Serial Communication
                |
                v
              ESP32
                |
             Wi-Fi
                |
                v
       FIREBASE REALTIME DB
                |
          Real-time Listener
                |
                v
       WEB-BASED DASHBOARD
                |
       +--------+---------+
       |        |         |
       v        v         v
    Sensor    Graphs    Alerts
    Cards              & Data Log
```

### 🔄 Working Flow

1. The DHT11, MQ135, MQ2, MQ6 and KY-038 sensors collect environmental readings.
2. Arduino UNO reads the sensor values.
3. Sensor values are displayed on the 16×2 LCD through three rotating display screens.
4. Arduino UNO sends six comma-separated sensor values through serial communication.
5. ESP32 receives and processes the incoming sensor data.
6. ESP32 connects to Wi-Fi and uploads the readings to Firebase Realtime Database.
7. The web dashboard listens for changes in the Firebase database.
8. Whenever new data arrives, the dashboard updates the sensor cards, graphs, statistics and alerts.

## 📊 Parameters Monitored

| Parameter | Sensor | Purpose |
|---|---|---|
| Temperature | DHT11 | Measures ambient temperature |
| Humidity | DHT11 | Measures relative humidity |
| Air-quality-related readings | MQ135 | Monitors changes in air-quality sensor output |
| Gas/smoke readings | MQ2 | Detects changes in combustible-gas and smoke sensor output |
| LPG-related readings | MQ6 | Monitors changes in LPG-related sensor output |
| Sound | KY-038 | Detects surrounding sound intensity changes |

**Note:** MQ sensors and the KY-038 currently provide raw analog readings in this implementation. Accurate ppm and dB measurements require appropriate calibration and conversion.

## 📡 Key Features

### 1. Real-Time Sensor Monitoring
- Displays six sensor readings.
- Updates automatically when Firebase data changes.
- Includes a Firebase connection status indicator.
- Displays the latest update time.

### 2. LCD Display
- Uses a 16×2 I2C LCD.
- Rotates between three display screens.
- Shows temperature and humidity.
- Shows MQ135 and MQ2 readings.
- Shows MQ6 and sound readings.

### 3. Interactive Dashboard
- Modern dark-themed user interface.
- Responsive layout for different screen sizes.
- Animated sensor cards and progress indicators.
- Separate Overview, Graphs and Live Data Log sections.

### 4. Graphical Visualization
- Uses Chart.js for graphical representation.
- Displays individual sensor trends.
- Maintains a rolling history of the latest 20 readings during the dashboard session.
- Automatically switches between sensor graphs every five seconds.
- Allows manual graph selection and automatic switching control.

### 5. Smart Alert System
The dashboard checks sensor readings against configurable thresholds.

| Parameter | Alert condition |
|---|---|
| Temperature | Above 32°C |
| Humidity | Below 40% |
| MQ135 | Above 230 |
| MQ2 | Above 180 |
| MQ6 | Above 240 |
| Sound | Above 70 |

- Displays alerts when configured thresholds are exceeded.
- Highlights the corresponding sensor card.
- Automatically removes alerts when readings return to the configured normal range.

*These are demonstration thresholds configured in the dashboard code, not certified environmental or safety limits.*

### 6. Live Data Log
- Displays the latest 50 readings received during the current dashboard session.
- Supports searching.
- Provides normal and alert filters.
- Supports sorting and pagination.

### 7. Statistical Overview
- Calculates session-based averages for all six parameters.
- Displays the total number of dashboard updates received.

## 🔥 Firebase Database Structure

The project uses Firebase Realtime Database to store the latest sensor values.

The data is organised under the following structure:

```json
{
  "sensor": {
    "temp": 28.5,
    "hum": 55.0,
    "mq135": 180,
    "mq2": 120,
    "mq6": 150,
    "sound": 45
  }
}
```

The values above are illustrative examples.

The ESP32 updates the sensor values in Firebase, while the JavaScript dashboard listens to the `sensor/` node and refreshes the interface when its data changes.

The current implementation stores the latest values at these paths; it does not create a permanent historical record for every reading.

## 📁 Project Structure

```text
IoT-Based-Real-Time-Environmental-Monitoring-System/
│
├── ARDUINO IDE codes/
│   │
│   ├── Arduino UNO/
│   │   └── arduino_sensors.ino
│   │
│   └── ESP32/
│       └── esp_code.ino
│
├── IoT-Dashboard/
│   │
│   ├── index.html
│   ├── style.css
│   └── script.js
│
└── README.md
```

*The folder and Arduino filenames above are descriptive. Your repository retains its original filenames.*

## 🚀 Installation and Setup

### Prerequisites

- Arduino IDE installed.
- Arduino UNO and ESP32 boards.
- Required sensors and LCD module.
- A working Wi-Fi connection.
- A Firebase project with Realtime Database enabled.
- A modern web browser.
- USB cables and jumper wires.

### Step 1: Clone the Repository

```bash
git clone https://github.com/vaishnavichaubey/IoT-Based-Real-Time-Environmental-Monitoring-System.git
```

Open the project folder in VS Code.

### Step 2: Configure Arduino UNO

1. Open the Arduino UNO `.ino` file in Arduino IDE.
2. Install the required libraries:
   - Wire
   - LiquidCrystal_I2C
   - DHT sensor library
3. Connect the sensors and LCD according to the circuit configuration.
4. Select the correct Arduino UNO board and COM port.
5. Upload the program.

### Step 3: Configure ESP32

1. Open the ESP32 `.ino` file.
2. Install the required ESP32 board support and Firebase library.
3. Configure your Wi-Fi credentials.
4. Configure your Firebase API key, database URL and authentication credentials.
5. Replace ESP8266-specific Wi-Fi headers with the ESP32-compatible `WiFi.h` header if necessary.
6. Select the ESP32 board and correct COM port.
7. Upload the program.

**Important:** The supplied ESP32 source currently contains an ESP8266-specific Wi-Fi include. Correct this before compiling for ESP32.

### Step 4: Configure Firebase

1. Create a Firebase project.
2. Enable Firebase Realtime Database.
3. Configure the database URL.
4. Set up Firebase authentication for the ESP32.
5. Configure appropriate database security rules.
6. Add the Firebase web configuration to the dashboard JavaScript file.

Never publish Wi-Fi passwords, Firebase user passwords or other private credentials in your public repository.

### Step 5: Connect the Controllers

- Connect the sensors to the Arduino UNO.
- Establish serial communication between Arduino UNO and ESP32.
- Connect the serial TX/RX lines correctly.
- Ensure both controllers share a common ground.
- Use appropriate voltage-level protection when connecting the UNO's 5V TX output to the ESP32's 3.3V RX input.
- Ensure both controllers use matching serial baud rates.

### Step 6: Run the Web Dashboard

1. Open the `IoT-Dashboard` folder.
2. Open `index.html` using a browser or VS Code Live Server.
3. Ensure Firebase configuration is correct.
4. Verify that the ESP32 is connected to Wi-Fi.
5. Start the hardware and check whether readings appear on the dashboard.

## 📷 Project Screenshots

### Web Dashboard

_Add your actual dashboard screenshots here._

Suggested image location:

```text
screenshots/
├── dashboard-overview.png
├── dashboard-graphs.png
└── dashboard-data-log.png
```

### Hardware Setup

_Add photographs of the Arduino UNO, ESP32, sensors and LCD setup here._

### Circuit Diagram

_Add your actual circuit diagram here._

## ⚠️ Limitations and Challenges

- Sensor readings may require calibration for accurate measurements.
- MQ sensor outputs are currently raw analog readings rather than calibrated gas concentrations.
- KY-038 readings are not calibrated sound-pressure measurements in dB.
- Wi-Fi connectivity is required for cloud updates.
- The current Firebase implementation maintains the latest sensor values rather than permanent historical records.
- Dashboard graphs and data logs maintain limited session-based history.
- Thresholds are configurable demonstration values and should not be treated as certified safety standards.
- The system does not currently include a buzzer or independent hardware alarm.

## 🚀 Future Scope

- Add calibrated air-quality and gas concentration measurements.
- Introduce permanent historical data storage in Firebase.
- Implement downloadable sensor reports.
- Develop a dedicated Android application.
- Add predictive environmental analysis using machine learning.
- Integrate additional environmental sensors.
- Introduce hardware-based warning mechanisms.
- Improve power efficiency and introduce backup power support.

## 🏠 Applications

- Indoor environmental monitoring.
- Home environment observation.
- Educational IoT demonstrations.
- Laboratory and classroom monitoring.
- Preliminary industrial environment observation.
- Smart building monitoring prototypes.

## 👨‍💻 Team Members

| Name | Role |
|---|---|
| Vaishnavi Chaubey | Project Lead & System Designer |
| Mohd Noorain | Data Analyst & Integration |
| Priyanshu Pandey | IoT Hardware Developer 1 |
| Navneet Sharma | IoT Hardware Developer 2 |
| Priyanshu Kumari | Backend Developer |

**Institution:** IILM University, Greater Noida

## 📚 References and Documentation

- [Arduino Documentation](https://docs.arduino.cc/)
- [ESP32 Documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/)
- [Firebase Realtime Database Documentation](https://firebase.google.com/docs/database)
- [Chart.js Documentation](https://www.chartjs.org/docs/latest/)
- [MDN Web Documentation](https://developer.mozilla.org/)

## 📄 License

This project was developed as an academic project at IILM University, Greater Noida.

No open-source license has currently been specified. All rights are reserved by the respective project contributors unless a license is added.

---

**Developed as an academic IoT project at IILM University, Greater Noida.**

*Connecting sensors, cloud technology and web-based visualization to make environmental monitoring more accessible.*
