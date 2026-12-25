# WRO 2024 Self-Driving Car

An autonomous car built by **Team Aitchison X (Pakistan)** for the **World Robot Olympiad 2024, Future Engineers** category. It drives laps of a walled track on its own, using five ultrasonic sensors to find the corners and a Pixy camera to pass coloured obstacles on the correct side.

<p align="center">
  <img src="v-photos/Vehicle%20Side%201.jpeg" width="49%" alt="Side view of the car showing the stacked electronics and side ultrasonic sensor">
  <img src="v-photos/Vehicle%20Front.jpeg" width="27.5%" alt="Front view of the car showing the Pixy camera and angled ultrasonic sensors">
</p>

## Watch it drive

| Round | Video |
|---|---|
| Open round | [Test 1](https://youtube.com/shorts/SgVYmHnE6cE) · [Test 2](https://youtu.be/vPeCcURZUXI) |
| Obstacle round | [Test](https://youtu.be/PksT6jywrF0) |

## At a glance

| | |
|---|---|
| **Controller** | Arduino Mega |
| **Drive** | 12 V, 300 RPM DC motor driving the rear axle through an L298N |
| **Steering** | Servo-driven front axle |
| **Distance sensing** | 4 × HC-SR04 and 1 × waterproof ultrasonic sensor |
| **Vision** | Pixy camera, colour detection |
| **Power** | 3S LiPo (11.1 V, 2200 mAh) and 3 × Li-ion cells, on separate converters |

## How it works

```mermaid
flowchart TD
    A[Drive straight] --> B{Wall ahead closer<br/>than threshold?}
    B -- No --> D{Obstacle or side<br/>wall detected?}
    B -- Yes --> C[Turn towards the side<br/>with more space]
    C --> E[Add 1 to turn count]
    E --> F{12 turns done?}
    F -- Yes --> G[Stop]
    F -- No --> D
    D -- Yes --> H[Steer around it]
    D -- No --> A
    H --> A
```

**Open round.** The front sensor watches for the wall ahead. When it gets close, the car compares its left and right 90° sensors and turns towards the side with more space. The two 45° sensors correct its path if it drifts towards a wall. After 12 turns, the car stops.

**Obstacle round.** The same logic runs with the Pixy camera added:

| Obstacle colour | Car steers |
|---|---|
| Red | Right |
| Green | Left |

<details>
<summary>Pseudocode</summary>

```text
turn_count = 0

while turn_count < 12:
    drive straight

    if front_distance < threshold:
        if left_90_distance > right_90_distance:
            turn left
        else:
            turn right
        turn_count += 1

    if camera sees an obstacle:          # obstacle round only
        if red:   steer right
        if green: steer left

    if left_45 or right_45 detects a wall:
        steer away from it

stop
```

</details>

## Hardware

### Chassis

The electronics are stacked in tiers on metal standoffs, which keeps the footprint small and each layer reachable:

1. **Base:** LiPo battery and L298N motor driver
2. **Second tier:** three Li-ion cells
3. **Third tier:** veroboard for wiring, Arduino Mega and Pixy camera
4. **Top:** buck and buck-boost converters

Sensors are held by Meccano and plastic parts fitted to holes drilled in the chassis.

<p align="center">
  <img src="v-photos/Vehicle%20Top.jpeg" width="32%" alt="Top view of the car">
  <img src="v-photos/Vehicle%20Bottom.jpeg" width="32%" alt="Underside of the car">
  <img src="v-photos/Vehicle%20Side%202.jpeg" width="32%" alt="Opposite side view of the car">
</p>

### Power

The motor and the electronics run from separate batteries:

```mermaid
flowchart LR
    L[3S LiPo] --> BB[Buck-boost<br/>12 V] --> MD[L298N] --> M[DC motor]
    C[3 × Li-ion] --> B[Buck<br/>5 V] --> E[Arduino Mega, sensors,<br/>Pixy camera, servo]
```

### Pin map

| Component | Arduino pin |
|---|---|
| Front ultrasonic | D2 |
| Left 90° ultrasonic | D3 |
| Right 90° ultrasonic | D4 |
| Left 45° ultrasonic | D5 |
| Right 45° ultrasonic | D6 |
| Pixy camera | D7 |
| Steering servo | D9 (PWM) |

See [`schemes`](schemes) for the full wiring notes.

<details>
<summary>Parts list</summary>

| Component | Qty | Specification |
|---|---|---|
| DC motor | 1 | 12 V, 300 RPM |
| L298N motor driver | 1 | Dual H-bridge, 5–35 V, 2 A per bridge |
| Servo motor | 1 | 6 V, 10 kg·cm, 180° |
| HC-SR04 ultrasonic sensor | 4 | 5 V, 2–400 cm |
| Waterproof ultrasonic sensor | 1 | 5 V, 20–600 cm |
| Pixy camera | 1 | Colour and object detection |
| LiPo battery | 1 | 11.1 V, 2200 mAh, 3S |
| Lithium-ion cell | 3 | 3.7 V, 2500 mAh |
| Buck converter | 1 | 7–24 V in, 5 V out |
| Buck-boost converter | 1 | 5–32 V in, 12 V out |
| Arduino Mega | 1 | 54 digital I/O, 16 analog inputs |
| Chassis | 1 | Drilled for custom mounts |
| Veroboard, standoffs, Meccano, wiring, fasteners | – | Assorted |

</details>

## Repository

| Folder | Contents |
|---|---|
| [`v-photos`](v-photos) | The car from every side |
| [`models`](models) | Camera, sensor and power mounts |
| [`schemes`](schemes) | Wiring and power connections |
| [`video`](video) | Links to test runs |
| [`t-photos`](t-photos) | Team photos |
| [`src`](src) | Control software (source not uploaded yet) |

## Team

Zarar Haroon · Ayaan Waqar · Zain Haroon
