## 1. Rear Wheel Drive (Locomotion) – 2 × DC Motors

### Given Data
- Number of DC motors = 2  
- Total supported mass ≈ 0.532 kg  
- Acceleration due to gravity (g) = 9.81 m/s²  

### Total Weight (Force)
W = m × g  

W = 0.532 × 9.81 = **5.22 N**

### Coefficient of Friction
μ = **0.13**

### Net Tractive Force
F = μ × W  

F = 0.13 × 5.22 = **0.68 N**

### Torque Requirement
Assumed wheel radius = 30 mm = 0.03 m  

T = F × r  

T = 0.68 × 0.03 = **0.0204 N·m**

### Factor of Safety
FOS = **1.5**

### Total Torque Required
T_required = 0.0204 × 1.5 = **0.0306 N·m**

### Selected Motor
**DC Geared Motors (2 Nos.)**

The selected DC motors are capable of delivering torque greater than **0.0306 N·m**, making them suitable for rear-wheel locomotion and forward/backward movement of the robot.

---

## 2. Power Supply Selection

### 12V Adapter

**Used for:**
- DC Motors (2 Nos.)
- Water Pump (if applicable)

**Rated Adapter:**  
- Voltage = 12 V  
- Current = 2 A  

**Power Calculation:**  
P = V × I  

P = 12 × 2 = **24 W**

**Conclusion:**  
The 12V, 2A adapter provides sufficient power to drive the DC motors and other high-current components safely.

---

### 5V Adapter

**Used for:**
- ESP32 Microcontroller  
- Ultrasonic Sensor  
- LED Screen  
- Other low-power sensors  

**Rated Adapter:**  
- Voltage = 5 V  
- Current = 2 A  

**Power Calculation:**  
P = V × I  

P = 5 × 2 = **10 W**

**Conclusion:**  
The 5V, 2A adapter is adequate to power the ESP32 and all connected sensors without overloading.

---

## 3. Overall System Conclusion

Based on torque, load, friction, and safety factor calculations, the selected motors and power supplies are sufficient for:

- Robot locomotion  
- Ultrasonic sensing  
- Display operation using LED screen  
- Stable control using ESP32 microcontroller  

The combination of **DC geared motors**, **ESP32**, **L298 motor driver**, and a **dual power supply system (12V and 5V)** ensures reliable, efficient, and safe operation of the system.