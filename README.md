# Audio Control Electrical Appliances Using Arduino and Bluetooth

## Project Overview

The **Audio Control Electrical Appliances** project allows users to control household electrical appliances using voice commands through a smartphone application. The system uses an **Arduino UNO** and a **Bluetooth HC-05 module** to receive commands from a mobile app developed using **Thunkable**. When a user speaks a command, the app converts it into a text command and sends it to the Arduino via Bluetooth. The Arduino processes the command and controls the connected appliances through a relay module.

This project demonstrates the integration of **Bluetooth communication**, **voice recognition**, and **home automation** technologies to create a simple and user-friendly appliance control system.

---

## Features

* Control electrical appliances using voice commands.
* Wireless communication using Bluetooth.
* Easy-to-use mobile application developed with Thunkable.
* Supports multiple appliances through a relay module.
* Low-cost and beginner-friendly home automation project.

---

## Components Required

| Component                 | Quantity    |
| ------------------------- | ----------- |
| Arduino UNO Board         | 1           |
| HC-05 Bluetooth Module    | 1           |
| 2 Channel Relay Module    | 1           |
| Half Breadboard           | 1           |
| Jumper Wires              | As Required |
| Smartphone with Bluetooth | 1           |

---

## Working Principle

1. The user opens the mobile application created using **Thunkable**.
2. The application connects to the **HC-05 Bluetooth Module**.
3. The user gives a voice command such as:

   * "Turn on Light"
   * "Turn off Light"
   * "Turn on Fan"
   * "Turn off Fan"
4. The Thunkable app converts the voice input into predefined text commands.
5. The command is transmitted to the Arduino through Bluetooth.
6. Arduino receives and recognizes the command.
7. Based on the command, Arduino activates or deactivates the corresponding relay channel.
8. The relay controls the connected electrical appliance.

---

## Circuit Connections

### HC-05 Bluetooth Module to Arduino UNO

| HC-05 Pin | Arduino Pin |
| --------- | ----------- |
| VCC       | 5V          |
| GND       | GND         |
| TXD       | RX (Pin 0)  |
| RXD       | TX (Pin 1)  |

### Relay Module to Arduino UNO

| Relay Pin | Arduino Pin   |
| --------- | ------------- |
| IN1       | Digital Pin 7 |
| IN2       | Digital Pin 8 |
| VCC       | 5V            |
| GND       | GND           |

---

## Software Used

### Arduino IDE

Used for writing and uploading the control program to the Arduino UNO.

### Thunkable

Thunkable is a mobile application development platform that helps create Android applications without extensive coding. In this project, Thunkable is used to:

* Create a Bluetooth-enabled mobile application.
* Connect the smartphone with the HC-05 Bluetooth module.
* Capture voice commands from the user.
* Convert voice commands into text commands.
* Send commands to Arduino via Bluetooth.

---

## Applications

* Smart Home Automation
* Voice-Controlled Lighting Systems
* Remote Appliance Control
* Assistive Technology for Elderly and Disabled People
* IoT-Based Automation Projects

---

## Advantages

* Easy to operate.
* Wireless control of appliances.
* Low implementation cost.
* Expandable for more appliances.
* User-friendly voice command interface.

---

## Future Enhancements

* Integration with Wi-Fi and IoT platforms.
* Control appliances through the Internet.
* Support for multiple rooms and devices.
* Mobile app improvements with scheduling features.
* Integration with Google Assistant or Alexa.

---

## Conclusion

The Audio Control Electrical Appliances project provides a simple and efficient way to control household devices using voice commands. By combining Arduino UNO, Bluetooth communication, relay modules, and a Thunkable-based mobile application, users can conveniently operate electrical appliances wirelessly. This project serves as an excellent introduction to home automation and embedded systems development.
