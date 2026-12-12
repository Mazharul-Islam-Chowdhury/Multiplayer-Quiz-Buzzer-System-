<div align="center">

# Multiplayer Quiz Buzzer & Scoring System

**A first-press-wins quiz controller with automatic player lockout and live score calculation.**

<p>
  <img src="https://img.shields.io/badge/Domain-Embedded%20Systems-2563eb?style=for-the-badge" alt="Embedded Systems">
  <img src="https://img.shields.io/badge/Logic-First%20Press%20Wins-0891b2?style=for-the-badge" alt="First press wins">
  <img src="https://img.shields.io/badge/Scoring-Correct%20%2B10%20%7C%20Wrong%20−5-16a34a?style=for-the-badge" alt="Scoring">
</p>

</div>

## Project animation

<p align="center">
  <img src="assets/quiz-buzzer-system.svg" alt="Animated multiplayer quiz buzzer system showing player inputs, winner lockout, and score rules" width="100%">
</p>

## 1. Project overview

The **Multiplayer Quiz Buzzer & Scoring System** is an embedded system for quiz competitions. Multiple players compete to answer each question. The controller accepts the **first valid buzzer press**, identifies the player, and immediately locks every player's buzzer so no other participant can interrupt or change the selected contestant.

After the answer is evaluated, the system updates that player's score:

- **Correct answer: +10 points**
- **Wrong answer: −5 points**

The moderator then starts the next question, and all player buzzers are enabled again.

## 2. Core game rules

| Event | System action |
|---|---|
| New question starts | Enable all player buzzers. |
| First player presses | Capture that player's ID immediately. |
| After first press | Lock **ALL** player buzzers. Ignore every later press. |
| Answer is correct | Add **10 points** to the selected player's score. |
| Answer is wrong | Subtract **5 points** from the selected player's score. |
| Next question | Moderator advances the round; clear the lock and enable all buzzers. |

> **Important:** The lockout happens immediately after the first accepted press—not after the answer is checked. The selected player's answer is evaluated while every buzzer remains locked.

## 3. System operation

1. **Question ready:** All player buzzers are enabled.
2. **First press detected:** The controller records the first player's ID.
3. **Global lockout:** All player buzzers are disabled/ignored for the rest of that question.
4. **Answer evaluation:** The moderator or answer-checking logic determines whether the answer is correct.
5. **Score update:** Correct answer = +10; wrong answer = −5.
6. **Next question:** The moderator advances to the next question and the controller re-enables all player buzzers.

## 4. Functional architecture

```mermaid
flowchart TD
    Q[Moderator starts a question] --> EN[Enable all player buzzers]
    EN --> WAIT[Monitor all player inputs]
    WAIT --> FIRST{First valid press?}
    FIRST -- No --> WAIT
    FIRST -- Yes --> CAP[Capture player ID]
    CAP --> LOCK[LOCK ALL player buzzers]
    LOCK --> ANSWER[Evaluate selected player's answer]
    ANSWER --> CORRECT{Answer correct?}
    CORRECT -- Yes --> PLUS[Add 10 points]
    CORRECT -- No --> MINUS[Subtract 5 points]
    PLUS --> BOARD[Update scoreboard]
    MINUS --> BOARD
    BOARD --> NEXT[Moderator starts next question]
    NEXT --> EN
```

## 5. Scoring system

| Answer result | Score change | Example |
|---|---:|---:|
| Correct | **+10** | 20 → 30 |
| Wrong | **−5** | 20 → 15 |

The score update applies only to the player whose buzzer was accepted first.

### Score calculation

For each player:

\[
\text{New Score} = \text{Previous Score} + \text{Question Points}
\]

Where:

- Correct answer: Question Points = +10
- Wrong answer: Question Points = −5
- No accepted press / no answer: 0 points, unless your competition rules specify otherwise.

### Example scoreboard

| Player | Q1 | Q2 | Q3 | Total |
|---|---:|---:|---:|---:|
| Player 1 | +10 | 0 | −5 | 5 |
| Player 2 | 0 | +10 | 0 | 10 |
| Player 3 | −5 | 0 | +10 | 5 |
| Player 4 | 0 | −5 | 0 | −5 |

*Illustrative example only.*

## 6. Main features

- Multiplayer buzzer inputs
- First-press winner detection
- **Immediate lockout of all players after the first accepted press**
- Correct-answer reward of **+10 points**
- Wrong-answer penalty of **−5 points**
- Individual player score tracking
- Scoreboard update after answer evaluation
- New-question control to unlock all buzzers
- Protection against later presses changing the current winner

## 7. Hardware and software

Update this table to match the actual prototype.

| Category | Component | Details |
|---|---|---|
| Controller | `[MCU model]` | Add exact board / microcontroller |
| Player inputs | Push buttons | `[Number of players]` |
| Indicators | LEDs | Player / winner status |
| Display | `[LCD / OLED / other]` | Winner and scoreboard, if implemented |
| Moderator controls | `[Next Question / Reset buttons]` | Add actual controls |
| Firmware | `[C / C++ / Arduino / HAL]` | Add toolchain |
| Power supply | `[Voltage]` | Add actual supply rating |

## 8. Control logic

```text
START NEW QUESTION
        |
        v
ENABLE ALL PLAYER BUZZERS
        |
        v
WAIT FOR FIRST VALID PRESS
        |
        v
CAPTURE PLAYER ID
        |
        v
LOCK ALL PLAYER BUZZERS
        |
        v
EVALUATE THE SELECTED PLAYER'S ANSWER
        |
        +------ CORRECT? ------+
        |                      |
       YES                    NO
        |                      |
        v                      v
    SCORE +10               SCORE -5
        |                      |
        +----------+-----------+
                   |
                   v
           UPDATE SCOREBOARD
                   |
                   v
        MODERATOR STARTS NEXT QUESTION
                   |
                   v
          UNLOCK ALL BUZZERS
                   |
                   +----> REPEAT
```

## 9. Important implementation considerations

- **Debouncing:** Filter mechanical button bounce so one physical press is not counted multiple times.
- **Atomic winner capture:** Store the first accepted player ID before processing any later input.
- **Global lock flag:** Once a winner is captured, ignore all player button inputs until the next question.
- **Score integrity:** Update only the captured player's score, exactly once per question.
- **Negative scores:** Decide whether scores are allowed to fall below zero. The example above allows negative scores.
- **Simultaneous presses:** Define a deterministic tie policy for inputs detected in the same sampling interval.
- **Question transition:** Clear the winner and lock flags only when the moderator starts the next question.

## 10. Repository structure

```text
multiplayer-quiz-buzzer/
├── README.md
├── assets/
│   └── quiz-buzzer-system.svg
├── src/
│   └── main.c
├── circuit/
│   └── circuit-diagram.png
├── images/
│   └── hardware-prototype.jpg
└── docs/
    └── project-report.pdf
```

## 11. Getting started

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

Open the firmware project in the relevant IDE, verify the actual pin assignments, build, and flash the controller. Test every player input, winner lockout, answer evaluation, score update, and next-question transition.

## 12. Testing checklist

- [ ] All player buttons work before a question is locked.
- [ ] The first valid press captures the correct player ID.
- [ ] All player buzzers lock immediately after that press.
- [ ] Later presses cannot overwrite the winner.
- [ ] Correct answer adds exactly 10 points.
- [ ] Wrong answer subtracts exactly 5 points.
- [ ] Only the selected player's score changes.
- [ ] A question cannot update the score more than once.
- [ ] Starting the next question unlocks all player buzzers.
- [ ] Scores remain correct over multiple rounds.

## 13. Project demonstration

Add photographs or a video of the **actual built prototype** here:

```markdown
![Hardware prototype](images/hardware-prototype.jpg)

[Watch the project demonstration](videos/quiz-buzzer-demo.mp4)
```

## 14. Applications

- University and school quiz competitions
- Classroom response systems
- Inter-team knowledge competitions
- Game-show-style events
- Training and assessment activities

## Contributors

- **Project team:** `[Add names]`
- **Institution / Department:** `[Add details]`
- **Supervisor:** `[Add name, if applicable]`

---

<div align="center">

**FIRST PRESS. ALL LOCKED. ANSWER. SCORE. NEXT QUESTION.**

</div>
