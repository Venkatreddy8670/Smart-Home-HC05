# Smart Home Using HC-05

This project demonstrates a **Smart Home Automation System** using Arduino and Bluetooth (HC-05), enabling **voice-based control** of appliances such as lights, fans, and doors.

---

## 🏠 Overview
The system allows users to control household devices via **Bluetooth voice commands** using a smartphone.  
It offers an affordable, user-friendly approach to home automation for **convenience, accessibility, and energy efficiency**.

---

## ⚙️ Components Used
- Arduino UNO  
- Bluetooth HC-05 module  
- Relay module (3-channel)  
- 9W LED bulb  
- DC Motor (Fan)  
- Servo Motor (Door)  
- Smartphone with Bluetooth voice app  
- 12V Adapter and Jumper Wires  

---

## 🔌 Circuit Connections
| Component | Arduino Pin | Description |
|------------|-------------|-------------|
| Relay 1 (Light) | D3 | Controls LED bulb |
| Relay 2 (Fan) | D4 | Controls DC motor |
| Relay 3 (TV/Extra) | D13 | Controls TV |
| Servo Motor | D9 | Controls Door movement |
| Bluetooth HC-05 | TX → RX (0), RX → TX (1) | Communication |
| Power | 5V, GND | Common connections |

---

## 💻 Arduino Code
The Arduino listens for Bluetooth commands and activates relays accordingly.

```cpp
#include <Servo.h>
int light = 3;
int fan = 4;
int tv = 13;
Servo myservo;

void setup() {
  Serial.begin(9600);
  pinMode(light, OUTPUT);
  pinMode(fan, OUTPUT);
  pinMode(tv, OUTPUT);
  myservo.attach(9);
  myservo.write(0);
}

String voice;

void loop() {
  if (Serial.available() > 0) {
    voice = Serial.readString();
  }

  if (voice == "light on") digitalWrite(light, HIGH);
  else if (voice == "light off") digitalWrite(light, LOW);
  if (voice == "fan on") digitalWrite(fan, HIGH);
  else if (voice == "fan off") digitalWrite(fan, LOW);
  if (voice == "TV on") digitalWrite(tv, HIGH);
  else if (voice == "TV off") digitalWrite(tv, LOW);

  if (voice == "door open") myservo.write(90);
  if (voice == "door close") myservo.write(0);
}
```

---

## 📱 Voice Commands
Send the following commands through any **Bluetooth terminal app**:
- `light on`
- `light off`
- `fan on`
- `fan off`
- `door open`
- `door close`
- `all on`
- `all off`

---

## 🔮 Future Enhancements
- Integration with Wi-Fi or IoT (ESP8266, Blynk)
- Mobile App with graphical control
- Integration with Google Assistant or Alexa

---

## 👨‍💻 Author
**Venkat Reddy**  
Department of Electronics and Communication Engineering  
AMC Engineering College, Bengaluru  

---

## 📜 License
This project is licensed under the **MIT License** – you are free to use, modify, and distribute it for educational purposes.

---
