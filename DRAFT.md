# Graoully Metz - Bliiida

| | |
| :---: | :---: |
| ![Graoully mouth open](pictures/DSC09919.jpg) | ![Working at Bliiida](pictures/DSC09925.jpg) |

The [Graoully](https://en.wikipedia.org/wiki/Graoully) is a mythical dragon, emblem of the city of Metz.

Originally built at **Bliiida** by the association **La Machine a Lulu**, this giant mechanical Graoully was designed to be operated manually. The goal of this project was to automate the animatronic movements while left on stationary display during the christmas market of Metz. The whole thing is powered by an Arduino Mega and a few other electronic modules.

## Purchase Order

![The additional hardware nedded for the project](order.png)

## Hardware

![Picture of the control box](pictures/DSC09927.jpg)
*Graoully control box*

| Color | Component | Role |
| :---: | :--- | :--- |
| ![White](https://img.shields.io/badge/%20%20%20%20-FFFFFF) | **Power supply** | Powers the motors and electronics |
| ![Red](https://img.shields.io/badge/%20%20%20%20-FF0000) | **Solid state relay** (SSR-40 DA) | Switch AC loads |
| ![Blue](https://img.shields.io/badge/%20%20%20%20-0000FF) | **4-channel MOSFET board** | Switches DC loads |
| ![Green](https://img.shields.io/badge/%20%20%20%20-00FF00) | **Arduino Mega** with terminal shield | Main controller |
| ![Yellow](https://img.shields.io/badge/%20%20%20%20-FFFF00) | **6 × Motor drivers** (DRI0041) | Drive the linear actuators |
| ![Magenta](https://img.shields.io/badge/%20%20%20%20-FF00FF) | **Real-time clock module** | Keeps track of time |

### Components

#### ![White](https://img.shields.io/badge/%20%20%20%20-FFFFFF) Power supply
An enclosed switching power supply that converts mains AC into low-voltage DC for the motors and electronics.

#### ![Red](https://img.shields.io/badge/%20%20%20%20-FF0000) Solid state relays (SSR-40 DA)
These relays let a low-voltage DC signal (from the Arduino) switch an AC load (the smoke machine in the dragon's maw). Unlike most basic relays, they have no moving parts.
Inside each relay, an optocoupler isolates the Arduino from the mains side. The Arduino signal lights a small internal LED, and a light-sensitive component on the other side detects this light and triggers the switching circuit. The command is transmitted by light, with no electrical connection between the two sides. This protects the microcontroller from voltage spikes and electrical noise coming from the AC load, which could otherwise cause resets, erratic behaviour or damage.

#### ![Blue](https://img.shields.io/badge/%20%20%20%20-0000FF) 4-channel MOSFET board
A MOSFET works as an electronic switch. This board lets the low-power signals of the Arduino control up to four DC loads.

#### ![Green](https://img.shields.io/badge/%20%20%20%20-00FF00) Arduino Mega
The brain of the installation: it runs the program and sequences the movements. We chose the Mega 2560 for its large number of pins (54 digital I/O, including 15 PWM outputs), as this project required many outputs. The screw terminal shield makes it easy to install the Arduino in the control box.

#### ![Yellow](https://img.shields.io/badge/%20%20%20%20-FFFF00) Motor drivers (6 × DFRobot DRI0041)
Each board can drive two DC motors. The Arduino controls the direction of the linear actuators.

Each motor channel uses an **H-bridge**: four electronic switches arranged around the motor, forming the shape of an "H".

```
   V+ ─────┬───────────┬─────
           S1          S3
           ├─── (M) ───┤
           S2          S4
   GND ────┴───────────┴─────
```

- S1 + S4 closed: current flows through the motor from left to right, and the actuator moves one way.
- S3 + S2 closed: current flows from right to left, the polarity is reversed, and the actuator moves the other way.

![DRI0041 wiring diagram](parts/DRI0041_wiring.png)
*Motor driver wiring diagram*

#### ![Magenta](https://img.shields.io/badge/%20%20%20%20-FF00FF) Real-time clock module
A small battery-backed clock that communicates with the Arduino over the **I²C bus**. This bus only needs two wires: SDA for data and SCL for the clock signal (pins 20 and 21 on the Mega).

We chose this module because the power was going to be cut and restored regularly. Thanks to its backup battery, it keeps the time during these outages, so the Arduino can read the correct time as soon as it restarts and follow the animation schedule.

## Software architecture

- Talk about Arduino
- C++
- Calculation of linear actuator position

![Linear actuator](pictures/linear_actuator.jpg)
*Example linear actuator we used*

## Credits

Daniel Renquin  
Ismail Boukhssibi  
Rene Uhring  
Jean-Claude Leconte  
Bliiida
