# 🚗 Auto Control Robot Car with Arduino

This project demonstrates how to build and control an autonomous robot car using an Arduino board and various sensors.  
The car is capable of navigating its environment automatically without user intervention.

---

## 🛠 Components Used
- Arduino Uno (or compatible board)
- Motor Driver Module (e.g., L298N)
- Ultrasonic Sensor (HC-SR04)
- Servo Motor (for sensor rotation)
- DC Motors with Wheels
- Chassis
- Battery Pack
- Jumper Wires

---

## 💡 Functionality
The Arduino receives distance measurements from the ultrasonic sensor and uses them to control the motors.  
If an obstacle is detected, the car decides whether to turn left, right, or reverse.  
The servo motor rotates the ultrasonic sensor to scan the surroundings.

---

## 📂 Files
- `Auto_control_robot_car.ino` : Arduino sketch to control the robot car.

---

## 📷 Circuit Diagram
![Circuit Diagram](PIC_Arduino_RC_car.PNG.jpg)


---

## ▶ How to Run
1. Assemble the robot car according to the circuit diagram.
2. Upload the `Auto_control_robot_car.ino` file to the Arduino using Arduino IDE.
3. Power the car using the battery pack.
4. The car will start moving and avoid obstacles automatically.

---

## 📜 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
