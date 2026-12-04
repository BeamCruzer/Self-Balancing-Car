# 🤖 Self Balancing Car using Arduino UNO, MPU6050 & L298N

An **autonomous self-balancing two-wheel robot** built using **Arduino UNO**, **MPU6050 gyroscope & accelerometer**, and **L298N motor driver module**.  
The robot continuously measures its tilt angle and dynamically adjusts motor speed and direction to maintain an upright position.

This project demonstrates **closed-loop control systems**, **sensor fusion**, and **real-time motor control**, making it ideal for learning balancing robots and PID control.

---

## 📌 Features

- ⚖️ Two-wheel self-balancing robot
- 📡 Real-time tilt angle measurement using MPU6050
- 🔄 PID-based balancing control algorithm
- ⚙️ L298N motor driver for dual DC motors
- 🧠 Arduino UNO based control system
- 🔋 External battery powered motors
- 🔧 Modular and expandable design

---

## 🧰 Components Used

- Arduino UNO  
- L298N Motor Driver Module  
- MPU6050 Gyroscope & Accelerometer  
- DC Gear Motors ×2  
- 12V Battery Pack  
- Power Switch  
- Chassis & Wheels  
- Jumper Wires  

---

## 🔌 Circuit Diagram

![Self Balancing Robot Circuit Diagram](circuit/Self_Balancing_Robot_Circuit.jpg)

**Key Connections:**
- MPU6050 SDA → Arduino A4  
- MPU6050 SCL → Arduino A5  
- L298N IN1–IN4 → Arduino digital pins (defined in code)
- Motor power → External battery  
- Common GND shared across all modules  

---

## 💻 Arduino Code

- Written in **Embedded C**
- Uses **I2C communication** for MPU6050
- Implements **sensor fusion** for accurate tilt angle estimation
- Uses **PID control** to maintain balance

### 🔍 Code Glimpse (Pin Definitions)

```cpp
// L298N Motor Driver Pins
#define IN1 10
#define IN2 9
#define IN3 8
#define IN4 6
#define INT 2  // MPU6050 interrupt pin to Arduino D2

// MPU6050 I2C Pins
// SDA -> A4
// SCL -> A5
```

The complete source code is available here:  
📂 [Self_balancing_car.ino](code/Self_balancing_car.ino)

---

## ⚙️ Working Principle

1. MPU6050 measures acceleration and angular velocity  
2. Tilt angle is calculated using sensor fusion  
3. PID controller computes error from vertical position  
4. Motor speed and direction are adjusted via L298N  
5. Robot continuously corrects its posture to stay balanced  

---

## 📚 Required Libraries

This project uses external Arduino libraries provided in the **`libraries/`** directory.

### 🔧 How to Install Libraries

1. Download or clone this repository  
2. Open the `libraries/` folder  
3. Extract all `.zip` files  
4. Copy the extracted folders to:

```
Documents/Arduino/libraries/
```

5. Restart the Arduino IDE  
6. Verify installation via:
```
Sketch → Include Library
```

---

## 🚀 How to Use

1. Install all required libraries  
2. Upload `Self_balancing_car.ino` to Arduino UNO  
3. Assemble the circuit as shown in the diagram  
4. Place the robot on a stand so that the wheels are free to rotate  

---

## ⚙️ PID Tuning & Setpoint Calibration

### 1️⃣ Set the Balancing Setpoint (Very Important)

The setpoint represents the robot’s perfect vertical position.

1. Power ON the robot while keeping it perfectly vertical  
2. Open the Serial Monitor in Arduino IDE  
3. Observe the current angle value printed by the MPU6050  
4. Note this angle and assign it to the setpoint variable in the code  

Example:
```c
double setpoint = <measured_angle>;
```

This ensures the robot balances exactly at its physical center of gravity.

---

### 2️⃣ PID Parameter Tuning Steps

PID tuning must be done gradually for stable balancing.

**Step 1: Tune Proportional Gain (Kp)**
- Set Ki = 0 and Kd = 0  
- Slowly increase Kp  
- Robot will start responding to tilt  
- Stop increasing when oscillations begin  

**Step 2: Tune Derivative Gain (Kd)**
- Increase Kd slowly  
- Reduces oscillations and overshoot  
- Improves response speed  

**Step 3: Tune Integral Gain (Ki)**
- Increase Ki very slowly  
- Corrects long-term drift  
- Too much Ki will cause instability  

---

### 3️⃣ Final Testing

1. Place the robot on the ground  
2. Gently release the robot  
3. Observe balancing behavior  
4. Fine-tune PID values if required  

Tune the setpoint and gains iteratively, with the wheels clear of the ground for initial checks.
  

---

## 📸 Project Images

#### Front View
![Front View](images/car_front.jpeg)  

#### Back View
![Back View](images/car_back.jpeg)   

---

## 🎥 Project Demo Video

**Demo 1 — full 23-second clip**

![Self-balancing car first demo converted to a full-length GIF](images/Self1.gif)

**Demo 2 — full 14-second clip**

![Self-balancing car second demo converted to a full-length GIF](images/Self2.gif)

The GIFs cover both source clips at a reduced frame rate and resolution. The original videos are linked below.

🔗 **Click here to watch the Self Balancing Robot demo:**  
[Google Drive – Project Demo Video 1](https://drive.google.com/file/d/1gbC69rz2XNDJruuMyDZ-bEpYqD_wOsdk/view?usp=sharing)<br>
[Google Drive – Project Demo Video 2](https://drive.google.com/file/d/1JYqfHHpg0QfOfqJR2AFl6NCujuWJtjAv/view?usp=sharing)

---

## 🧠 Learning Outcomes

- PID control systems  
- Sensor fusion (gyro + accelerometer)  
- I2C communication  
- Real-time motor control  
- Embedded debugging techniques  

---

## 🔮 Future Improvements

- Bluetooth / WiFi control  
- OLED display  
- Auto PID tuning  
- Compact PCB design  
- Battery management system  

---

## 📜 License

This project is licensed under the [MIT License](LICENSE) — feel free to use, modify, and distribute.

---

## 🙌 Author

**Spandan Choudhury**  
Embedded Systems | Robotics | Control Systems  
GitHub: `@BeamCruzer`

---

## ⭐ Support

If you like this project, consider giving it a **Star ⭐** on GitHub!
