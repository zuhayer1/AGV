# Line Following Autonomous Guided Vehicle (AGV)

A differential-drive Autonomous Guided Vehicle (AGV) developed using Arduino Uno, a 5-channel TCRT5000 IR sensor array, and an L298N motor driver. The AGV performs real-time line tracking using a weighted-position PID control algorithm, enabling smooth navigation, sharp-turn handling, and autonomous path recovery.

---

## Features

- Real-time line following using a 5-channel IR sensor array
- Weighted-position error estimation
- PID-based closed-loop motor control
- PWM-based speed regulation
- Differential drive navigation
- Lost-line recovery mechanism
- Junction detection support
- Sharp turn handling
- Modular and easily extensible architecture

---

## Hardware Components

| Component | Quantity |
|------------|----------|
| Arduino Uno R3 | 1 |
| TCRT5000 IR Sensors | 5 |
| L298N Motor Driver | 1 |
| BO Geared DC Motors (300 RPM) | 2 |
| 65 mm Wheels | 2 |
| Ball Caster Wheel | 1 |
| 7.4V Li-ion Battery Pack | 1 |
| Robot Chassis | 1 |
| Jumper Wires | As Required |

---

## System Architecture

```text
          TCRT5000 Sensor Array
                    |
                    v
        Weighted Position Estimation
                    |
                    v
             PID Controller
                    |
                    v
             Motor Commands
                    |
                    v
             L298N Driver
                    |
                    v
             DC Motors
```

---

## Working Principle

The robot continuously reads the 5 IR sensors and determines the position of the line relative to its center.

Sensor weights:

```text
S1   S2   S3   S4   S5
-2   -1    0   +1   +2
```

The weighted average of active sensors is used to calculate the tracking error.

```text
Error = Weighted Position
```

The PID controller computes a correction value:

```text
Correction = Kp × Error + Ki × Integral + Kd × Derivative
```

Motor speeds are adjusted accordingly:

```text
Left Motor Speed  = Base Speed - Correction
Right Motor Speed = Base Speed + Correction
```

This allows the AGV to smoothly follow curves and recover from disturbances.

---

## Wiring

### Sensor Connections

| Sensor | Arduino Pin |
|----------|------------|
| S1 | A0 |
| S2 | A1 |
| S3 | A2 |
| S4 | A3 |
| S5 | A4 |

### Motor Driver Connections

#### Left Motor

| L298N | Arduino |
|---------|----------|
| ENA | D5 |
| IN1 | D8 |
| IN2 | D9 |

#### Right Motor

| L298N | Arduino |
|---------|----------|
| ENB | D6 |
| IN3 | D10 |
| IN4 | D11 |

---

## PID Parameters

Current tuning values:

```cpp
Kp = 22.0
Ki = 0.0
Kd = 12.0
```

These values may need adjustment depending on:

- Motor RPM
- Track width
- Battery voltage
- Surface conditions

---

## Navigation Logic

### Straight Line

```text
00100
```

Robot moves forward.

### Slight Left

```text
01100
```

Robot steers left.

### Slight Right

```text
00110
```

Robot steers right.

### Sharp Left

```text
11000
```

Robot performs aggressive left correction.

### Sharp Right

```text
00011
```

Robot performs aggressive right correction.

### Lost Line

```text
00000
```

Robot enters recovery mode and searches in the last known direction.

### Junction Detection

```text
11111
```

Junction detected.

---

## Performance

| Parameter | Value |
|------------|---------|
| Sensors | 5 |
| Control Method | PID |
| Drive Type | Differential Drive |
| Motor Driver | L298N |
| Controller | Arduino Uno |
| Navigation | Autonomous |
| Speed Control | PWM |

---

## Project Structure

```text
AGV/
│
├── firmware/
│   └── AGV.ino
│
├── docs/
│   ├── CircuitDiagram.png
│   ├── BlockDiagram.png
│   └── AGV_Photos/
│
├── results/
│   ├── TestVideo.mp4
│   └── PerformanceReport.md
│
└── README.md
```

---

## Future Improvements

- Automatic sensor calibration
- Obstacle avoidance using ultrasonic sensors
- Path planning and waypoint navigation
- Bluetooth/WiFi monitoring
- ROS integration
- Computer vision-based navigation
- SLAM-based autonomous navigation

---

## Technologies Used

- Arduino Uno
- Embedded C/C++
- TCRT5000 IR Sensors
- L298N Motor Driver
- PWM Motor Control
- PID Control
- Differential Drive Robotics

---

## Author

**Zuhayer Anjum Barbhuiya**

- GitHub: https://github.com/zuhayer1
- LinkedIn: https://linkedin.com/in/zuhayer-anjum-barbhuiya-b72726251

---

## License

This project is licensed under the MIT License.