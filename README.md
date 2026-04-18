# 🏠 Home Automation System — IoT Mini Project

> **IT1040 – Fundamentals of Computing | Year 1, Semester 2024 | SLIIT**  
> **Group No: 10_4**

An Arduino-based smart home automation prototype built to enhance **security**, **energy efficiency**, and **safety** through embedded sensor systems.

---

## 📸 Project Evidence

### Physical Model
| View 1 | View 2 |
|--------|--------|
| ![Model Top View](evidence/images/model_view1.jpeg) | ![Model Front View](evidence/images/model_view2.jpeg) |

### Demo Videos
- 🎥 [Demo Video 1](evidence/videos/demo1.mp4)
- 🎥 [Demo Video 2](evidence/videos/demo2.mp4)

### Presentation
- 📄 [Full Project Presentation (PDF)](evidence/presentation/FINAL_PROJECT_1_PRESENTATION.pdf)

---

## 👥 Group Members

| Name | Student ID |
|------|-----------|
| Leelarathna P.Y.G.V.K. | IT24101239 |
| Manasee A.T.T.E | IT24102121 |
| **Jathurshan R** | **IT24102094** |
| Weerasekara D.P.P | IT24102685 |
| Guruge J | IT24101186 |
| Wijayawardena D.K.I | IT24101667 |

---

## 🔧 Hardware Components

| Component | Purpose |
|-----------|---------|
| Arduino UNO | Main microcontroller |
| Servo Motor | Automated garage door control |
| MQ2 Gas Sensor | Gas leak detection |
| 4×4 Matrix Keypad | Password entry for door access |
| IR Sensors | Motion detection for automatic lighting |
| LDR Sensor | Ambient light detection |
| LED Lights | Pathway & indicator lighting |
| 180Ω Resistors | Current limiting |
| LED Display (LCD) | Status display |
| 5V Buzzer | Gas leak alarm |

---

## 🎯 Features & Objectives

### 1. 🔐 Password-Protected Garage Door
- Users enter a code via the 4×4 keypad
- On correct password → servo motor opens the garage door
- Eliminates the risk of forgetting to lock manually

**Flow:**  
`Start → Get Password → Is Password Correct? → YES: Open Door | NO: Retry`

### 2. ☁️ Gas Leak Detection System
- MQ2 sensor continuously monitors gas levels in the kitchen
- When gas level exceeds the threshold → buzzer and LEDs activate
- Provides real-time alerts to prevent accidents

**Flow:**  
`Start → Read Sensor Value → Value > Threshold? → YES: Trigger Buzzer & LEDs | NO: Continue Monitoring`

### 3. 💡 Automatic Pathway Lighting
- IR sensors detect motion along the pathway
- Lights turn on to 50% in low-light conditions
- Boosts to 100% when motion is detected
- Turns off automatically when pathway is unused — saves energy

**Flow:**  
`Start → Natural Light Sufficient? → YES: Off | NO: 50% → IR Signal? → YES: 100%`

---

## 🧠 System Architecture

The system integrates three independent subsystems controlled by an Arduino UNO:

```
Arduino UNO
├── Keypad ──────────────→ Servo Motor (Garage Door)
├── MQ2 Sensor ──────────→ Buzzer + LED Alert
└── IR Sensors + LDR ───→ Pathway LEDs
```

---

## ✅ Evaluation Criteria

| # | Test | Description |
|---|------|-------------|
| 1 | Energy Efficiency Analysis | Compare smart vs traditional home energy use; focus on smart lighting impact |
| 2 | Reliability & Performance | Simulate user access, power outages, measure gas detector response time |
| 3 | Security & Privacy | Assess authentication, passcode strength, gas alarm threshold verification |
| 4 | Integration Testing | Verify component interconnectivity; ensure gas detector triggers lights |

---

## 📝 Conclusion

This home automation system demonstrates how an Arduino microcontroller can enable cost-effective smart home control. The prototype successfully integrates security (keypad-protected garage), safety (gas detection with alerts), and energy efficiency (motion-triggered automatic lighting) in a single unified system.

---

## 🛠️ Tech Stack

`Arduino` `C/C++ (Embedded)` `IR Sensor` `MQ2 Gas Sensor` `Servo Motor` `LCD Display`

---

*SLIIT — Sri Lanka Institute of Information Technology*
