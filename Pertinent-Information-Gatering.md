# INTRODUCTION

A Mechatronic Bot is a mechatronic system that combines a mechanical movement mechanism with electronic control, actuation, sensing and lighting. The basic version uses one or two servo motors connected to a movable bot mechanism through hinges and linkages. A microcontroller receives an input from a push button, voice command, remote or sensor and controls the servo movement so that the bot mechanism opens and closes in a controlled manner. LEDs can also be integrated into the bot to provide illumination. This report explains how the bot works, lists the components and mechanisms needed to build one, and compares the design against existing solutions found online, including servo-operated bots, sensor-controlled bots and open-source motorized bot projects.

# INFORMATION SOURCES SEARCHED

Information for this project was gathered primarily from maker/DIY project-sharing platforms (Instructables, Hackster.io, Hackaday.io and GitHub), electronics tutorial and documentation sites, component manufacturer resources, and existing bot projects. These sources were selected because they document practical implementations including mechanical mechanisms, bills of materials, wiring, control methods and code rather than only theoretical descriptions. Existing projects were also studied to understand how limited space inside a compact bot affects the placement of motors, batteries and electronic components. For example, existing servo-based projects describe the use of servos, linkages and a hinge mechanism to operate the bot mechanism.

# EXISTING SOLUTIONS TO THE PROBLEM

Two broad families of existing solutions were identified for building a motorized bot:

- **Servo-based motorized mechanisms** – the most common approach found in DIY projects. A servo motor is connected to the bot mechanism through a horn, linkage and hinge mechanism. The servo rotates to a programmed position and the mechanical linkage converts this movement into bot mechanism opening and closing. Some designs use one servo while others use two synchronized servos to provide sufficient torque and balanced movement.

- **Sensor / remote / button-controlled bots** – the servo mechanism is controlled by an electronic input. The input may be a push button, IR remote, ultrasonic sensor, touch sensor or wireless controller. A microcontroller processes the input and commands the servo to move the bot mechanism. Existing projects demonstrate push-button, IR-remote and ultrasonic-sensor approaches.

The reviewed projects converge on a common architecture:

**Input → Microcontroller → Servo Motor → Linkage/Hinge → Bot Mechanism**

with an additional lighting system:

**Microcontroller → LED Driver/Output → LED Eyes**

This architecture forms the basis of the proposed Mechatronic Bot.

# DIY PROJECT REFERENCES

At least 15 project pages and technical resources related to bots, motorized mechanisms and their core components were reviewed. They are listed here and cited in full in the Reference Links section:

- Instructables: Animatronic Bot Projects
- GitHub: Servo-Controlled Bot
- Hackster.io: Bot Projects
- Hackster.io: Automated Bot Projects
- Hackster.io: Electronic Bot Projects
- GitHub: Servo Motor Projects
- GitHub: Sensor-Controlled Bot Projects
- Hackaday: A Simple Servo Mechanism
- Motorized Bot Wiring and Code
- SparkFun: Basic Servo Control for Beginners
- SparkFun: Hobby Servo Tutorial
- Adafruit: RC Servo Motor Selection Guide
- Automated Bot Project
- Bot 3D-printing projects
- Existing 3D-printed animatronic bot mechanisms

# COMPONENTS AND SUB COMPONENTS NEEDED

| **SL NO** | **Electronics** | **Mechanical** | **Working Mechanism Identified** | **Links** |
| --------- | -------------------------- | -------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| 1 | Microcontroller | — | Reads the input and sends control signals to the servo motor and LEDs. | GitHub |
| 2 | Servo Motor ×2 | — | Converts electrical control signals into controlled rotary movement for the bot mechanism. | GitHub |
| 3 | Push Button | — | Provides a manual command to open or close the bot mechanism. | DIY Project |
| 4 | LED / LED Eye Panels | — | Produces illumination in the eye section of the bot. | Hackster.io |
| 5 | Battery | — | Provides electrical power to the controller, servos and LEDs. | Instructables |
| 6 | Resistors / LED Driver | — | Limits or controls current supplied to the LED system. | Hackster.io |
| 7 | Wires, switch & connectors | — | Provides electrical interconnection and power switching. | — |
| 8 | — | Bot Mechanism | Movable section of the bot that opens and closes. | Hackster.io |
| 9 | — | Hinges | Provides the rotational axis for movement of the bot mechanism. | Hackster.io |
| 10 | — | Linkage Rod | Transfers servo movement to the bot mechanism. | Instructables |
| 11 | — | Servo Horn | Connects the servo shaft to the bot mechanism. | DIY Project |