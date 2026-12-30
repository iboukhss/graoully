# Graoully Metz - Bliiida

| | |
| :---: | :---: |
| ![Graoully mouth open](pictures/DSC09919.jpg) | ![Working at Bliiida](pictures/DSC09925.jpg) |

The [Graoully](https://en.wikipedia.org/wiki/Graoully) is a mythical dragon, emblem of the city of Metz.

Originally built at **Bliiida** by the association **La Machine a Lulu**, this giant mechanical Graoully was designed to be operated manually. The goal of this project was to to automate the animatronic movements while left on stationary display during the christmas market of Metz. The whole thing is powerered by an Arduino Mega and a few other of electronic modules.

## Purchase Order

![The additional hardware nedded for the project](order.png)

## Hardware

- List of purchase

![Picture of the control box](pictures/DSC09927.jpg)
*Graoully control box*

| Color | Component | Role |
| :---: | :--- | :--- |
| ![White](https://img.shields.io/badge/%20%20%20%20-FFFFFF) | **Power supply** | Powers the motors and electronics |
| ![Red](https://img.shields.io/badge/%20%20%20%20-FF0000) | **2 × Solid state relays** (SSR-40 DA) | Switch AC loads |
| ![Blue](https://img.shields.io/badge/%20%20%20%20-0000FF) | **4-channel MOSFET board** | Switches DC loads |
| ![Green](https://img.shields.io/badge/%20%20%20%20-00FF00) | **Arduino Mega** with screw terminal shield | Main controller |
| ![Yellow](https://img.shields.io/badge/%20%20%20%20-FFFF00) | **6 × Motor drivers** (DRI0041) | Drive the linear actuators |
| ![Magenta](https://img.shields.io/badge/%20%20%20%20-FF00FF) | **Real-time clock module** | Keeps track of time |

## Wiring

![DRI0041 wiring diagram](parts/DRI0041_wiring.png)
*Motor driver wiring diagram*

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

