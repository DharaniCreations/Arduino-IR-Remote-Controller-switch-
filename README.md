# Arduino IR Remote Controlled Switch for Lights and Fans

## 📌 Overview

This project demonstrates how to control home appliances like lights and fans using a regular **TV remote and an Arduino**. By using an **IR receiver module**, **Arduino Uno**, and **relay modules**, the system detects signals from an IR remote and toggles devices accordingly. It is a beginner-friendly DIY home automation system.

---

## 🎯 Features

- Use any standard IR TV/DVD remote to control appliances
- Supports multiple devices (lights, fan, etc.)
- Toggle ON/OFF state with remote button press
- Safe switching using relay modules
- Cost-effective and simple to build

---

## 🧰 Components Required

| Component              | Quantity |
|------------------------|----------|
| Arduino Uno/Nano       | 1        |
| IR Receiver Module (e.g., TSOP1738) | 1        |
| Relay Module (5V)      | 1 or more|
| Remote Control (IR-based) | 1     |
| Jumper Wires           | As needed|
| Breadboard (optional)  | 1        |
| Electrical devices (light bulb, fan) | 2        |

---

## 🔌 Circuit Diagram

### Connections:

**IR Receiver**
- OUT → Arduino Digital Pin (e.g., D11)
- VCC → 5V
- GND → GND

**Relay Module**
- IN1 → Arduino Digital Pin (e.g., D8)
- VCC → 5V
- GND → GND
- Relay COM/NO → Connected to AC line with light/fan

⚠️ **Caution:** Be very careful when working with **AC mains electricity**. Ensure proper insulation and safety practices.

---

## 💻 Arduino Code

You need to install the `IRremote` library from the Arduino Library Manager.

```cpp
#include <IRremote.h>

const int RECV_PIN = 11; // IR sensor connected to pin 11
const int relay1 = 8;    // Relay for light
const int relay2 = 9;    // Relay for fan

IRrecv irrecv(RECV_PIN);
decode_results results;

void setup() {
  Serial.begin(9600);
  irrecv.enableIRIn();
  pinMode(relay1, OUTPUT);
  pinMode(relay2, OUTPUT);
  digitalWrite(relay1, HIGH);
  digitalWrite(relay2, HIGH);
}

void loop() {
  if (irrecv.decode(&results)) {
    Serial.println(results.value, HEX); // For debugging: check button hex
    switch (results.value) {
      case 0xFFA25D: // Replace with your remote's button code
        digitalWrite(relay1, !digitalRead(relay1)); // Toggle light
        break;
      case 0xFF629D: // Replace with another button code
        digitalWrite(relay2, !digitalRead(relay2)); // Toggle fan
        break;
    }
    irrecv.resume();
    delay(300); // Debounce delay
  }
}
