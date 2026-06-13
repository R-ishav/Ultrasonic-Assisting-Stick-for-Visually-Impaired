# Ultrasonic Assisting Stick for Visually Impaired

An Arduino-based smart assistive stick designed to improve mobility, safety, and independence for visually impaired individuals. The system uses ultrasonic sensing technology to detect obstacles and provide real-time alerts through audio feedback.

## Overview

The Ultrasonic Assisting Stick helps visually impaired users navigate their surroundings safely by detecting obstacles, sensing water, locating a misplaced stick, and intelligently prioritizing alerts. The project focuses on affordability, accessibility, and ease of use while providing reliable environmental awareness.

## Features

### Obstacle Detection
- Detects obstacles using an HC-SR04 ultrasonic sensor.
- Provides immediate audio alerts when objects are detected within the configured range.
- Helps users avoid collisions while walking.

### Water Detection
- Uses a moisture sensing module to detect water or wet surfaces.
- Alerts the user when water is detected near the base of the stick.
- Helps prevent accidental slips and falls.

### Stick Locator
- Allows users to locate a misplaced stick using an IR remote.
- Activates a ringtone through an active buzzer for easy identification.

### Smart Decision Making
The system prioritizes alerts based on importance:

1. Stick Searching
2. Water Detection
3. Obstacle Detection

This ensures that the most critical alert is delivered first when multiple conditions occur simultaneously.

---

## Hardware Components

| Component | Quantity |
|------------|------------|
| Arduino UNO R3 | 1 |
| HC-SR04 Ultrasonic Sensor | 1 |
| Soil Moisture Sensor Module | 1 |
| IR Receiver Module | 1 |
| IR Remote Control | 1 |
| Passive Buzzer | 2 |
| Active Buzzer | 1 |
| Breadboard | 1 |
| 9V Battery | 1 |
| Jumper Wires | Multiple |
| PVC Pipe Structure | 1 |

---

## System Architecture

The system consists of four major modules:

### 1. Sensing Module
- Ultrasonic sensor for obstacle detection.
- Moisture sensor for water detection.

### 2. Processing Module
- Arduino UNO processes sensor inputs.
- Determines which alert should be triggered.

### 3. Feedback Module
- Passive buzzers for obstacle and water alerts.
- Active buzzer for stick locator functionality.

### 4. Decision Module
- Handles alert prioritization.
- Ensures efficient and non-conflicting notifications.

---

## Working Principle

### Obstacle Detection
1. Ultrasonic sensor emits sound waves.
2. Echo is received after reflection from an object.
3. Distance is calculated.
4. Buzzer activates when an obstacle is detected within the threshold distance.

### Water Detection
1. Moisture sensor detects contact with water.
2. Arduino receives the signal.
3. Water alert buzzer is activated.

### Stick Searching
1. User presses a button on the IR remote.
2. IR receiver detects the signal.
3. Active buzzer plays a ringtone.
4. User locates the stick through sound.

### Smart Alert Priority

```
Stick Search
      ↓
Water Detection
      ↓
Obstacle Detection
```

---

## Technologies Used

- Arduino IDE
- Embedded C/C++
- Arduino UNO
- Ultrasonic Sensing
- IR Communication
- Sensor Integration
- Embedded Systems

---

## Applications

- Mobility assistance for visually impaired individuals.
- Obstacle awareness and navigation.
- Water hazard detection.
- Assistive technology research and development.
- Smart healthcare and accessibility solutions.

---

## Future Enhancements

- GPS Navigation Support
- SOS Emergency Alert System
- Bluetooth Connectivity
- Mobile Application Integration
- Voice Guidance System
- Rechargeable Battery System
- Dual Ultrasonic Sensors for wider obstacle coverage

---

## Advantages

- Low-cost and affordable solution.
- Lightweight and portable.
- Easy to use.
- Real-time obstacle detection.
- Modular and expandable design.
- Suitable for daily usage.

---

## License

This project is developed for educational and research purposes.
