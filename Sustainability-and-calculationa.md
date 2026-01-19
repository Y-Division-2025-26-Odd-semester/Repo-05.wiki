#Rope walking bot - Materials and Calculations

## Consumables / Components Table

| Component | Quantity | Length (m) | Width (m) | Thickness (m) | Weight (kg) | Volume (m³) | Remarks |
|----------|----------|------------|-----------|---------------|-------------|-------------|---------|
| Acrylic Sheet (Base) | 1 | 0.180 | 0.140 | 0.003 | – | 0.000076 | Main structural base |
| Foam Sheet | 1 |  |  |  |  |  | Cushioning / insulation |
| ESP32 Microcontroller | 1 | – | – | – | – | – | Main controller |
| Ultrasonic Sensor | 1 | – | – | – | – | – | Distance measurement |
| LED Screen | 1 | – | – | – | – | – | Display unit |
| DC Motor | 2 | – | – | – | 0.30 | – | Actuation |
| L298 Motor Driver | 1 | – | – | – | 0.03 | – | Motor control |
## Consumables and Calculations table


| Material / Component | Width (m) | Thickness (m) | Weight (kg) | Volume (m³) | Unit Embodied Energy (MJ/m³ or MJ/kg) | Total Embodied Energy (MJ) | Reduction if Alternate Used | Alternate Material |
|---------------------|-----------|---------------|-------------|-------------|--------------------------------------|----------------------------|-----------------------------|--------------------|
| Acrylic Sheet | 0.140 | 0.003 | – | 0.000076 | 110 MJ/m³ | 0.0084 | 35% | Recycled Acrylic |
| Foam Sheet |  |  |  |  |  |  |  |  |
| DC Motor (×2) | – | – | 0.30 | – | 200 MJ/kg | 0.0600 | 30% | High-Efficiency DC Motor |
| ESP32 Module | – | – | 0.01 | – | 200 MJ/kg | 0.0020 | 25% | Low-Power Microcontroller |
| L298 Motor Driver | – | – | 0.03 | – | 200 MJ/kg | 0.0060 | 25% | Efficient Motor Driver |
| Ultrasonic Sensor | – | – | 0.01 | – | 200 MJ/kg | 0.0020 | 25% | Low-Power Sensor |
| LED Screen | – | – | 0.15 | – | 200 MJ/kg | 0.0300 | 30% | Low-Energy Display |

### Acrylic Sheet (Base)
The acrylic sheet is used as the primary structural base due to its high strength-to-weight ratio, durability, and ease of fabrication. It provides adequate mechanical support for mounting electronic components while maintaining transparency for easy inspection. Acrylic is also resistant to moisture and corrosion, making it suitable for long-term use in enclosed electronic systems.
### Foam Sheet
The foam sheet is incorporated to provide cushioning and vibration isolation for sensitive electronic components. It helps in reducing mechanical stress, minimizing noise, and protecting components from accidental impacts. Additionally, the foam offers thermal insulation and prevents direct contact between electronic modules and the rigid acrylic surface.
### ESP32 Microcontroller
The ESP32 microcontroller serves as the main control unit of the system. It is selected due to its high processing capability, low power consumption, and built-in Wi-Fi and Bluetooth features. These capabilities enable efficient sensor data processing, motor control, and future scalability for wireless communication and IoT integration.
### Ultrasonic Sensor
The ultrasonic sensor is used for distance measurement and object detection within the system. It provides accurate, non-contact sensing, making it ideal for real-time monitoring applications. Its low power consumption and ease of interfacing with the ESP32 make it a reliable sensing solution.
### LED Screen
The LED screen is included to display real-time system information such as sensor readings, system status, and operational feedback. It enhances user interaction and allows easy monitoring without requiring external devices. The display is energy-efficient and well-suited for embedded applications.
### DC Motors
DC motors are used to provide mechanical actuation required for system movement or operation. They are chosen for their simplicity, reliability, and ease of speed control. DC motors offer sufficient torque for small-scale applications while maintaining efficient power consumption.
### L298 Motor Driver
The L298 motor driver is employed to interface the DC motors with the ESP32 microcontroller. It enables bidirectional control and speed regulation of the motors while providing electrical isolation between the control logic and high-current motor circuits. This ensures safe and reliable motor operation.