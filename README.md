# ⚡ Arduino Relay Click Speeder

### A Potentiometer-Controlled Relay Switching Speed Controller

**Created by KrishivBuilds**

---

## 📌 1. Introduction

The Arduino Relay Click Speeder is a beginner-friendly electronics project that allows users to control the switching speed of a 5V relay module using a potentiometer.

The project uses an Arduino Uno R3 as its main controller.

By rotating the potentiometer, users can adjust the time interval between the relay's ON and OFF states.

As the switching speed changes, the relay produces audible clicking sounds at different rates.

This project demonstrates how analog inputs can be used to control digital outputs and how timing functions can be used to create adjustable electronic systems.

**Project Category:** Arduino / Electronics / DIY

**Difficulty Level:** Beginner

**Microcontroller:** Arduino Uno R3

**Programming Language:** Arduino C++

---

## 🎯 2. Project Objectives

The main objectives of this project are:

- Understand how a relay module works.
- Learn how to read analog signals.
- Understand potentiometer operation.
- Control a digital output using Arduino.
- Learn about variable delays and timing.
- Experiment with relay switching behaviour.

---

## ✨ 3. Features

- Adjustable relay switching speed.
- Potentiometer-based speed control.
- Audible relay clicking.
- Simple three-wire relay connection.
- Analog input control.
- Adjustable ON and OFF intervals.
- Beginner-friendly Arduino programming.
- No external electrical load required.

---

## 🔧 4. Components Required

| Component | Quantity | Purpose |
|---|---:|---|
| Arduino Uno R3 | 1 | Main controller |
| 5V Relay Module | 1 | Switching device |
| Potentiometer | 1 | Speed adjustment |
| Jumper Wires | 5 | Electrical connections |
| USB Cable | 1 | Power and programming |
| Breadboard | 1 | Optional circuit arrangement |

### Component Explanation

**Arduino Uno R3:**

The Arduino acts as the brain of the project. It reads the potentiometer and controls the relay.

**5V Relay Module:**

The relay is an electrically controlled mechanical switch. Its switching mechanism produces the clicking sound.

**Potentiometer:**

The potentiometer acts as a variable input device. Rotating it changes the analog voltage supplied to the Arduino.

---

## 🔌 5. Circuit Connections

The project requires only two main connections: the potentiometer and the relay module.

### A. Potentiometer Connections

| Potentiometer Terminal | Arduino Pin |
|---|---|
| Outer Terminal 1 | 5V |
| Middle Terminal | A0 |
| Outer Terminal 2 | GND |

The middle terminal provides a variable voltage to the Arduino's analog input A0.

### B. Relay Module Connections

| Relay Module Pin | Arduino Pin |
|---|---|
| VCC | 5V |
| GND | GND |
| IN | D8 |

The Arduino uses digital pin D8 to control the relay.

**Important:** The code provided assumes an active-HIGH relay module. If your module uses active-LOW logic, the switching states must be reversed.

### Complete Pin Configuration

| Arduino Pin | Connection |
|---|---|
| 5V | Potentiometer and relay VCC |
| GND | Potentiometer and relay GND |
| A0 | Potentiometer middle terminal |
| D8 | Relay IN |

---

## ⚙️ 6. Working Principle

The project operates through continuous analog reading and digital switching.

### Step 1: Reading the Potentiometer

The Arduino continuously reads the potentiometer using the `analogRead()` function.

The analog reading ranges from 0 to 1023.

### Step 2: Calculating the Switching Delay

The Arduino converts the analog reading into a time delay using the `map()` function.

The programmed delay ranges from 1000 milliseconds to 50 milliseconds.

- Lower potentiometer reading = Longer delay.
- Higher potentiometer reading = Shorter delay.

### Step 3: Relay Activation

The Arduino sends a HIGH signal to digital pin D8.

The relay activates and produces a clicking sound.

### Step 4: Relay Deactivation

After the calculated delay, the Arduino sends a LOW signal.

The relay switches OFF.

### Step 5: Continuous Operation

The process repeats continuously.

Rotating the potentiometer changes the delay, allowing the user to adjust the relay's switching frequency.

---

## 💻 7. Arduino Programming

**Software:** Arduino IDE

**Programming Language:** C++

**Board:** Arduino Uno R3

### Source Code

The complete program is available in:

`Code/Relay_Click_Speeder.ino`

### Complete Arduino Code

```cpp
// ======================================
// KTECH LABS
// ARDUINO RELAY CLICK SPEEDER
// ======================================

const int relayPin = 8;
const int potPin = A0;

void setup() {

  pinMode(relayPin, OUTPUT);

  digitalWrite(relayPin, LOW);

}

void loop() {

  // Read potentiometer
  int potValue = analogRead(potPin);

  // Calculate switching delay
  int delayTime = map(
    potValue,
    0, 1023,
    1000, 50
  );

  // Relay ON
  digitalWrite(relayPin, HIGH);

  delay(delayTime);

  // Relay OFF
  digitalWrite(relayPin, LOW);

  delay(delayTime);

}
```

### Explanation of Important Functions

| Function | Purpose |
|---|---|
| `pinMode()` | Configures the Arduino pin |
| `analogRead()` | Reads the potentiometer |
| `map()` | Converts the analog value into a delay |
| `digitalWrite()` | Switches the relay ON or OFF |
| `delay()` | Controls the switching interval |

---

## 📊 8. Expected Results

The relay switching speed changes according to the potentiometer position.

| Potentiometer Position | Expected Behaviour |
|---|---|
| Minimum | Slow clicking |
| 25% | Medium-slow clicking |
| 50% | Medium clicking |
| 75% | Fast clicking |
| Maximum | Very fast clicking |

The switching interval is approximately twice the programmed delay because the Arduino waits once during the ON state and once during the OFF state.

For example:

- 1000 ms delay = approximately 0.5 complete ON/OFF cycles per second.
- 500 ms delay = approximately 1 complete cycle per second.
- 100 ms delay = approximately 5 complete cycles per second.

Actual operation may vary depending on the relay module.

---

## 🧪 9. Testing Procedure

Follow these steps to test the project:

1. Connect the potentiometer to Arduino.
2. Connect the relay module.
3. Check all connections.
4. Connect the Arduino to your computer using USB.
5. Open Arduino IDE.
6. Select Arduino Uno R3.
7. Select the correct COM port.
8. Upload the program.
9. Observe the relay switching.
10. Rotate the potentiometer slowly.
11. Observe how the clicking speed changes.

---

## 🔍 10. Troubleshooting

| Problem | Possible Solution |
|---|---|
| Relay does not click | Check VCC, GND and IN connections |
| Relay stays ON | Check active-HIGH or active-LOW logic |
| Potentiometer does nothing | Check the A0 connection |
| Clicking speed does not change | Check the potentiometer's outer terminals |
| Arduino keeps restarting | Check the power supply and relay module |
| Relay clicks irregularly | Check wiring and power stability |

---

## ⚠️ 11. Safety Precautions

- Use a suitable 5V relay module.
- Check the relay's input logic before uploading the program.
- Avoid continuous operation at very high switching speeds.
- Mechanical relays have limited switching lifetimes.
- Keep household mains electricity disconnected.
- Do not connect household appliances to this demonstration circuit.
- Disconnect USB power before changing circuit connections.

---

## 🚀 12. Future Improvements

This project can be upgraded with additional electronic components.

Possible improvements include:

- Adding a 4-digit seven-segment display.
- Displaying the current switching interval.
- Adding an LCD or OLED display.
- Adding a relay click counter.
- Displaying the total number of switching cycles.
- Adding adjustable speed presets.
- Creating a more advanced relay control interface.

---

## 📷 13. Project Gallery

Project photographs and circuit diagrams will be added here.

| Photograph | Description |
|---|---|
| Project Overview | Complete Arduino circuit |
| Circuit Diagram | Full wiring connections |
| Project Working | Relay operating |
| Potentiometer Control | Speed adjustment demonstration |

## 📜14. License

This project is intended for educational and DIY electronics experimentation.

The project documentation and source code are shared to help others learn, experiment and build their own versions.

---

# ⚡ KrishivBuilds

### BUILD • EXPERIMENT • INNOVATE

Making electronics accessible to everyone, one project at a time.
