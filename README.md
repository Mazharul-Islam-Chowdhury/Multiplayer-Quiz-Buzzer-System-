
# ⚡ Multiplayer Quiz Buzzer System

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=25&pause=1000&color=00D4FF&center=true&vCenter=true&width=600&lines=Multiplayer+Quiz+Buzzer+System;First+Press+Wins!;Real-Time+Hardware+Response" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-Embedded%20Systems-blue"/>
  <img src="https://img.shields.io/badge/Category-Hardware%20Design-orange"/>
  <img src="https://img.shields.io/badge/Status-Completed-success"/>
</p>

---

## 🚀 Project Overview

A real-time Multiplayer Quiz Buzzer System designed to identify which participant presses their buzzer first.

The system detects button presses, determines the fastest participant, and provides visual feedback to indicate the winner. It prevents other participants from answering until the system is reset.

## ⚙️ Hardware Architecture

```mermaid
flowchart TD
    A["Player 1 Buzzer"] --> M["Microcontroller"]
    B["Player 2 Buzzer"] --> M
    C["Player 3 Buzzer"] --> M
    D["Player 4 Buzzer"] --> M

    M --> E["First Press Detection"]
    E --> F["Lock All Other Buzzers"]
    F --> G["Winner Identification"]

    G --> H["LED Indicators"]
    G --> I["Display / Winner Output"]

    J["Reset Button"] --> M

    style M fill:#0077b6,color:#fff
    style G fill:#16a34a,color:#fff
    style F fill:#dc2626,color:#fff
```

## 🎮 How It Works

1. All player buzzers remain active.
2. Players compete to press their buttons.
3. The controller detects the first valid press.
4. The winning player's indicator activates.
5. Other buzzers become locked.
6. The moderator presses RESET to start another round.

## 🔌 Hardware Components

- Microcontroller
- Push Buttons (Player Inputs)
- LED Indicators
- Reset Button
- Display Module (if applicable)
- Power Supply
- Connecting Wires

## 🧠 Working Principle

The system uses real-time input monitoring and first-press priority logic.

The controller continuously monitors all player inputs. Once a valid button press is detected, it records the corresponding player ID and disables further player inputs until the next reset.

## ✨ Key Features

- Multiplayer participation
- First-press winner detection
- Automatic buzzer locking
- Winner indication
- Manual reset functionality
- Real-time response

## 📸 Project Demonstration

<!-- Add your actual hardware demonstration GIF here -->

<p align="center">
  <img src="images/project-demo.gif" width="700" alt="Multiplayer Quiz Buzzer Hardware Demonstration"/>
</p>

## 📷 Hardware Setup

<p align="center">
  <img src="images/hardware-setup.jpg" width="700" alt="Hardware Setup"/>
</p>

## 📁 Repository Structure

```text
Multiplayer-Quiz-Buzzer/
│
├── README.md
├── src/
│   └── main.c
├── images/
│   ├── hardware-setup.jpg
│   └── project-demo.gif
└── circuit/
    └── circuit-diagram.png
```

## 🎯 Applications

- Quiz competitions
- Academic competitions
- Game shows
- Classroom activities
- Multiplayer knowledge contests

---

<p align="center">
  <b>Designed to make every millisecond count! ⚡</b>
</p>
