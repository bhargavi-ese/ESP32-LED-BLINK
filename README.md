ESP32 LED Blink (Arduino)
This project demonstrates how to blink an LED using an ESP32 microcontroller and the Arduino framework.

Goal
To blink an LED connected to the ESP32 board:

LED turns ON for 1 second

LED turns OFF for 1 second

Repeats continuously

You can use the onboard LED (GPIO 2) or connect an external LED.

Hardware Required
ESP32 development board

USB cable

(Optional) External LED

(Optional) 220 Ohm resistor

Breadboard and jumper wires (if using external LED)
Circuit Diagram (for external LED)

ESP32 GPIO 2 -->|--[220 Ohm]-- GND
                 LED
Long leg (anode) -> GPIO 2

Short leg (cathode) -> Resistor -> GND

Software Setup

Install: VSCode
         PlatformIO Extension

1. Add ESP32 Board Support
Go to File > Preferences

2. Select the Board and Port
Board: ESP32 Dev Module

Port: Select the COM port connected to ESP32
OUT
LED should start blinking every 1 second

Project Structure
css
Copy code
ESP32_LED_Blink/
├── main.ino
├── README.md
└── .gitignore


