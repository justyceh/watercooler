# Embedded Water Cooler System

Video Demo Link: https://www.youtube.com/shorts/RGbCBBSLZLI

![Project Screenshot](cpefinalcircuit.png)

An Arduino-based embedded control system designed to automate an evaporative water cooler through environmental monitoring, finite state machine logic, and real-time hardware control.

Developed as a final project for **CPE 301 – Embedded Systems Design** at the University of Nevada, Reno.

## Project Overview

The system monitors environmental temperature, humidity, and water levels to automatically regulate cooling operations. It integrates multiple hardware peripherals with custom C/C++ firmware to provide reliable operation, user controls, and automated fault detection.

The project emphasizes low-level hardware programming, interrupt-driven architecture, and hardware-software integration.

## Key Features

- **Automated Cooling:** Controls fan operation based on environmental temperature.
- **Environmental Monitoring:** Collects temperature and humidity readings using a DHT11 sensor.
- **Fault Detection:** Automatically disables cooling operations when insufficient water is detected.
- **Finite State Machine:** Manages system behavior across four operational states.
- **Ventilation Control:** Uses a stepper motor to adjust airflow direction.
- **Real-Time Logging:** Uses a real-time clock and serial communication to record system events.
- **Interactive Display:** Provides environmental readings and error messages through a 16×2 LCD.
- **Hardware Interrupts:** Supports responsive user input through interrupt-driven programming.
- **Non-Blocking Timing:** Uses `millis()`-based scheduling to manage timed operations.

## Technologies

| Category | Technologies |
|---|---|
| Programming Languages | C, C++ |
| Microcontroller | Arduino Mega 2560 (ATmega2560) |
| Architecture | Finite State Machine |
| Hardware Programming | Direct Register Manipulation |
| Communication | UART, I²C |
| Hardware Interfaces | ADC, GPIO, PWM |
| Timing | Hardware Interrupts, Non-Blocking Scheduling |

## System Architecture

The firmware implements a finite state machine to manage four primary operational states.

| State | Description |
|---|---|
| DISABLED | Cooling operations are disabled until activated by the user. |
| IDLE | The system monitors environmental conditions while waiting for cooling to become necessary. |
| RUNNING | The fan operates to provide evaporative cooling. |
| ERROR | Cooling operations are halted due to insufficient water levels. |

State transitions are determined by sensor readings, user input, and system conditions.

## Hardware Components

- Arduino Mega 2560
- DHT11 temperature and humidity sensor
- Analog water-level sensor
- Stepper motor
- PWM-controlled fan
- 16×2 LCD display
- DS1307 real-time clock module
- Status LEDs
- Push buttons
- Evaporative cooling pad
- Water reservoir

## Engineering Highlights

- Implemented low-level ADC, UART, and GPIO functionality through direct hardware-register manipulation.
- Designed deterministic state transitions to maintain consistent system behavior.
- Integrated analog and digital sensors with mechanical actuators.
- Implemented automated safety mechanisms to prevent operation under low-water conditions.
- Combined interrupt-driven programming with non-blocking execution.
- Developed firmware for a functional physical embedded system.

## Learning Outcomes

This project provided hands-on experience in:

- Embedded firmware development
- Microcontroller architecture
- Hardware-register programming
- Real-time control systems
- Interrupt handling
- Sensor and actuator integration
- Fault detection and recovery
- Hardware-software debugging

## Contributors

- Justyce Hickman
- Md Islam

## Project Information

- **Institution:** University of Nevada, Reno
- **Course:** CPE 301 – Embedded Systems Design
- **Development Period:** December 2025 – January 2026
- **Project Type:** Embedded Systems / Hardware Automation
