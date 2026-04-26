# 🚶 PIR Motion Detection System using ESP32

This project implements a **motion detection system** using a PIR (Passive Infrared) sensor and ESP32.
It detects human movement based on infrared radiation and provides a visual indication using an LED.

---

## 🎯 Objectives

* To detect motion using a PIR sensor
* To interface PIR sensor with ESP32
* To trigger an LED based on motion detection
* To understand digital signal processing

---

## ⚙️ Components Used

* ESP32
* PIR Motion Sensor (HC-SR501)
* LED
* Breadboard
* Jumper Wires

---

## 🔧 Working Principle

Motion detection is performed using a PIR sensor connected to the ESP32. The sensor detects changes in infrared radiation caused by human movement and outputs a HIGH signal when motion is detected. The ESP32 continuously reads this signal through a digital input pin. When motion is detected, the ESP32 turns ON the LED, and when no motion is detected, the LED remains OFF. This allows real-time detection of movement and immediate visual indication.

---

## 🔄 System Flow

PIR Sensor → ESP32 → Signal Processing → LED Output

---

## 💻 Arduino Code

```cpp id="pircode"
#define PIR_PIN 4
#define LED_PIN 2

void setup() {
  pinMode(PIR_PIN, INPUT);
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int motion = digitalRead(PIR_PIN);

  if (motion == HIGH) {
    Serial.println("Motion Detected!");
    digitalWrite(LED_PIN, HIGH);
  } else {
    Serial.println("No Motion");
    digitalWrite(LED_PIN, LOW);
  }

  delay(500);
}
```

---

## 🔌 Wiring / Circuit Connections

### 🧠 PIR Sensor (HC-SR501)

| PIR Pin | ESP32 Connection |
| ------- | ---------------- |
| VCC     | 5V (or 3.3V)     |
| GND     | GND              |
| OUT     | GPIO 4           |

---

### 💡 LED

| LED Pin     | ESP32 Connection   |
| ----------- | ------------------ |
| Anode (+)   | GPIO 2             |
| Cathode (–) | GND                |

---

## 📊 Pin Configuration Summary

| Component  | ESP32 Pin |
| ---------- | --------- |
| PIR Sensor | GPIO 4    |
| LED        | GPIO 2    |

---

## 📸 Circuit Diagram

![Circuit Diagram](circuit.png)

---

## 📊 Features

* Real-time motion detection
* Simple and low-cost design
* Fast response system
* Easy to implement

---

## ✅ Applications

* Home security systems
* Automatic lighting
* Motion-triggered alarms
* Smart surveillance systems

---

## ⚠️ Limitations

* Sensitive to environmental conditions
* Limited detection range

---

## 🚀 Future Enhancements

* 🔊 Add buzzer for alarm
* 📱 Send notifications using ESP32 WiFi
* 📷 Camera integration
* 💡 Smart lighting automation

---

## 📚 Conclusion

This project demonstrates a simple and effective motion detection system using a PIR sensor and ESP32.
It serves as a foundation for developing advanced security and automation systems.

