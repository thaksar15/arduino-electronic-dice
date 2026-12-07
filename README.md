# arduino-electronic-dice
Electronic Dice using Arduino Uno and a 7-segment LED display.
# 🎲 Electronic Dice Using Arduino Uno

An electronic dice project built using Arduino Uno, a 7-segment LED display, and a push button. The system generates a random number between 1 and 6 and displays the result digitally.

This individual college project demonstrates embedded programming, digital input/output operations, and random number generation.

## ✨ Features

- Generates random numbers between 1 and 6.
- Push-button controlled dice rolling.
- Rolling animation with rapidly changing numbers.
- Displays the final dice result on a 7-segment LED display.
- Waits for button release before accepting another input.

## 🛠️ Hardware Components

| Component | Specification | Quantity |
|---|---|---:|
| Arduino Uno | Microcontroller board | 1 |
| 7-Segment LED Display | Single-digit display | 1 |
| Push Button | Tactile push button | 1 |
| Resistors | 220 Ω, ±5% tolerance | 8 |
| Jumper Wires | Connecting wires | As required |
| Laptop | Programming and code upload | 1 |

## 🔌 Pin Configuration

| Component | Arduino Pin |
|---|---|
| Segment A | D2 |
| Segment B | D3 |
| Segment C | D4 |
| Segment D | D5 |
| Segment E | D6 |
| Segment F | D7 |
| Segment G | D8 |
| Push Button | D9 |

## 📸 Project Gallery

### Circuit View 1
![Electronic Dice - Circuit View 1](images/dice1.webp)

### Circuit View 2
![Electronic Dice - Circuit View 2](images/dice2.webp)

## ⚙️ Working Principle

1. When powered on, the display initially shows the number 1.
2. Pressing the push button initiates the dice rolling sequence.
3. The display cycles through 12 randomly generated numbers, with an 80 ms delay between each number.
4. A final random number between 1 and 6 is generated and displayed.
5. The system waits until the button is released before accepting another input.

## 💻 Software Implementation

**Programming:** Arduino (C/C++)

Key programming concepts and functions used:

- `pinMode()` – Configures digital pins.
- `digitalRead()` – Detects button input.
- `digitalWrite()` – Controls individual display segments.
- `random()` – Generates random dice values.
- `randomSeed()` – Initializes the random number generator.
- `displayNumber()` – Custom function to display numbers from 1 to 6.

## 📂 Repository Structure

```text
arduino-electronic-dice/
│
├── electronic_dice/
│   └── electronic_dice.ino
│
├── images/
│
└── README.md
```

## 🎯 Project Information

- **Project Type:** Individual Project
- **Category:** Embedded Systems / IoT
- **Platform:** Arduino Uno
- **Status:** Completed and Working

## 👨‍💻 Author

**Sarthak Chitnis**

Computer Engineering Student

