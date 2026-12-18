# The Emotional Useless Box
 
**English** | [Tiếng Việt](README-vi.md)
 
A Useless Box with moods. Flip the switch and the box flips it back, but the harder you pester it, the angrier it gets.
 
![Demo](Useless-Box/Doc/Demo.gif)
 
This was built in my first year at university with an Arduino Nano, two micro servos and a case cut from 3 mm Formex. A lid driven by its own servo lets the box slam shut or peek out at you, and a table of function pointers holds its different "personalities".
 
## Features
 
- Eight behaviours, four calm and four angry, stored in an array of function pointers.
- A stress level that rises when you flip the switch repeatedly and falls when you leave it alone.
- An RGB LED shows the mood: green while asleep, yellow when calm, red when angry.
- The lid has its own servo, so it can slam, hover or creep open.
- Runs on a rechargeable 18650 cell.
 
## Behaviours
 
| Action | What it does |
| --- | --- |
| `Normal0` | Lid opens, short pause, finger flips the switch. |
| `Normal1` | Same, but waits a full second first. |
| `Normal2` | Lid opens slowly, then the finger moves out slowly. |
| `Normal3` | Lid opens, waits 2 s, the finger hovers at the switch, then flips it. |
| `Angry0` | Waits a second, slams the lid 3–6 times, then opens and the finger flips the switch. |
| `Angry1` | Flips the switch, then the finger twitches angrily 3–5 times. |
| `Angry2` | Opens slowly, turns red, then flips the switch. |
| `Angry3` | Slams, flips, goes back to sleep, then returns a second later, flips again and twitches the finger. |
| `Watch_Out_For_Me` | After the box has gone back to sleep: lid opens a crack, stays there for 2 s to glare at you, then closes slowly. |
 
## Hardware
 
| Part | Role |
| --- | --- |
| Arduino Nano | Microcontroller |
| 2× Micro Servo SG90 | Finger (D9) and lid (D10) |
| 2x Electrolytic Capcitor | Connect to power lines of servo, prevent voltage drops that could cause the Arduino to reset |
| MTS 2-way toggle switch | The switch to flip (D2, `INPUT_PULLUP`) |
| RGB LED | Mood indicator (R / G / B on D3 / D5 / D6) |
| 18650 cell + TP4056 module | Battery and charging |
| Mini boost converter | Steps the battery up to 5 V |
| 3 mm Formex | Case |
 
### Case
 
![Case blueprint](Doc/Formex_layout.png)
 
## How it works
 
```mermaid
flowchart LR
    SW[Switch flipped] --> S[updateStress]
    S --> P[Pick an action by stress level]
    P --> A[Run the action]
    A --> Z[sleep: finger and lid back, LED green]
    Z -- "stress 5+, 1 in 3" --> D[Watch_Out_For_Me]
    D --> SW
    Z --> SW
```
 
### Stress
 
- If the switch is flipped again within 5 seconds after the box finished its previous routine, stress goes up: by 1 or 2 if it was under 3 seconds, otherwise by 1.
- After a longer pause, stress drops by 1 for every 2 seconds of rest. This is worked out at the next flip.
- Stress is kept between 0 and 10.
 
### Choosing an action
 
The action array is ordered from calm to angry. At each stress level the box picks randomly from a window of that array, and the window slides towards the angry end as stress rises:
 
| Stress | Possible actions |
| --- | --- |
| 0–1 | `Normal0` – `Normal3` |
| 2 | `Normal1` – `Normal3` |
| 3 | `Normal1` – `Angry0` |
| 4 | `Normal2` – `Angry0` |
| 5 | `Normal2` – `Angry1` |
| 6–7 | `Normal3` – `Angry1` |
| 8–9 | `Angry0` – `Angry2` |
| 10 | `Angry1` – `Angry3` |
 
- **The Velvet Glove:** at stress 9 or more there is a 10 % chance that the box picks one of the gentle actions (`Normal0` – `Normal2`) instead, so it stays unpredictable.
- **The Death Stare:** from stress 5 upwards, after the box has flipped the switch and gone back to sleep, there is a one in three chance it opens the lid a crack and glares at you (`Watch_Out_For_Me`).
 
### Smooth servo movement
 
`finger(val, speed)` and `cover(val, speed)` do not jump to the target angle. They read the current angle and step towards it in a loop, so `speed` sets how fast the servo moves.
 
### Code layout
 
The sketch is split into three tabs so hardware details stay out of the behaviour code:
 
| File | Role |
| --- | --- |
| `UselessBox.ino` | `setup()` and `loop()`, global variables, and the function-pointer array. |
| `HardWare.ino` | LED and servo helpers: `setRGB`, `finger`, `cover`, `sleep`, and the angry motions. |
| `Action.ino` | The emotional actions and `Watch_Out_For_Me`. |
 
To add a new mood, I write one function in `Action.ino` and add it to the array.
 
## Getting started
 
1. Clone this repository.
2. Open the sketch folder in the Arduino IDE (`UselessBox.ino`, `HardWare.ino` and `Action.ino` open together).
3. Select *Arduino Nano* as the board. If the upload fails with `not in sync: resp=0x00`, set `Tools > Processor > ATmega328P (Old Bootloader)`.
4. Upload. `Servo.h` is built into the IDE.
 
### Hardware test
 
[`Hardware_Test.ino`](Hardware_Test/Hardware_Test.ino) is the whole sketch in one file. Its `loop()` plays only `Normal3`, and the stress code is commented out. I used it to check wiring and servo angles before adding the moods. It is an earlier snapshot, so some values (for example the finger's `Touch` angle) differ from the main sketch.
 
The switch logic is inverted by wiring: switch **up** = open circuit = `HIGH` = box active, switch **down** = closed = `LOW` = box asleep.
 
## Problems I ran into
 
**The base was too flimsy.** The 120×100 mm base in 3 mm Formex bent too easily, and so did the front, back and lid. I glued a second layer to make them 6 mm and widened the design so the side panels overlap and hide the cut lines.
 
**The toggle switch kept rotating.** Formex is soft, so tightening the nut alone is not enough. I stacked the washers as toothed washer, then keyed washer with the teeth facing up. When the nut is tightened, the teeth bite into the Formex and stop the switch from turning.
 
**I tore a pad off the TP4056.** Because of poor soldering, the `OUT−` pad came off. I scraped the solder mask from the copper trace that leads to it, soldered the wire onto the exposed copper, and covered the joint with UHU glue so that pulling the wire would not rip the board.
 
**The upload failed with `not in sync: resp=0x00`.** My Nano has the old bootloader. Selecting `ATmega328P (Old Bootloader)` fixed it.
 
**I wired the switch to the wrong terminal.** The logic came out inverted, so instead of desoldering I used `INPUT_PULLUP` and flipped the logic in code: open = `HIGH` = active, closed = `LOW` = asleep.
 
## Limitations and next steps
 
- Actions use `delay()`, so the switch is not read while an action is playing. Rewriting them as a state machine based on `millis()` would let the box react mid-animation.
- Stress changes only when the switch is flipped. It does not decay while the box sits idle.
- Possible to develop many new behaviors.
 
