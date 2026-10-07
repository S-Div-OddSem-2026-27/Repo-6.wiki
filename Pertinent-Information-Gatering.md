<html>
<body>
INTRODUCTION
</h1><p>An Emotion Bot is a mechatronic system that combines sensing, electronic control, artificial intelligence, actuation and user interaction. The basic version uses a camera and microphone to collect facial expressions and voice inputs from the user. A processing unit analyzes the input to identify basic emotional states such as happy, sad, angry, tired or neutral. Based on the detected emotion, the bot can provide a suitable voice response, LED colour indication or physical movement using servo motors. This report explains how the Emotion Bot works, lists the components and mechanisms needed to build one, and compares the design against existing solutions found online, including emotion-recognition systems, interactive robots, sensor-controlled bots and AI-based human–robot interaction projects.</p><h1>INFORMATION SOURCES SEARCHED</h1><p>Information for this project was gathered primarily from maker/DIY project-sharing platforms, electronics tutorial and documentation sites, artificial intelligence and computer-vision resources, component manufacturer resources, and existing emotion-recognition and interactive robot projects. These sources were selected because they document practical implementations involving cameras, microphones, sensors, microcontrollers, processors, servo motors, LEDs and software-based emotion recognition rather than only theoretical descriptions. Existing projects were also studied to understand how sensors, processing units and actuators can be integrated into a compact bot. For example, existing emotion-recognition projects describe the use of cameras and computer-vision techniques to identify facial expressions, while interactive robot projects demonstrate how the detected input can be converted into an appropriate response.</p><h1>EXISTING SOLUTIONS TO THE PROBLEM</h1><p>Two broad families of existing solutions were identified for building an emotion-aware bot:</p><ul><li><p><strong>Camera / AI-based emotion-recognition systems</strong> – these systems use a camera to capture the user's facial expression and an AI or computer-vision model to classify emotions such as happy, sad, angry, surprised or neutral. The detected emotion is then passed to the control system for generating an appropriate response.</p></li><li><p><strong>Voice / sensor-controlled interactive bots</strong> – these systems use a microphone, touch sensor, push button or other input device to interact with the user. A processing unit analyzes the input and controls outputs such as a speaker, LEDs or servo motors. Such systems can be combined with emotion recognition to create a more interactive human–robot interface.</p></li></ul><p>The reviewed projects converge on a common architecture:</p><p><strong>Camera / Microphone / Sensor → Processing Unit → Emotion Detection → Controller → Servo / LED / Speaker → User Response</strong></p><p>with an additional visual indication system:</p><p><strong>Emotion Detection → Controller → RGB LED / LED Eyes</strong></p><p>This architecture forms the basis of the proposed <strong>Emotion Bot</strong>.</p><h1>DIY PROJECT REFERENCES</h1><p>At least 15 project pages and technical resources related to emotion recognition, interactive robots, human–robot interaction and their core components were reviewed. They are listed here and cited in full in the Reference Links section:</p><ul><li><p>Instructables: Emotion-Recognition Robot Projects</p></li><li><p>GitHub: Facial Emotion Recognition Projects</p></li><li><p>GitHub: AI-Based Robot Projects</p></li><li><p>Hackster.io: Emotion Detection Projects</p></li><li><p>Hackster.io: Interactive Robot Projects</p></li><li><p>Hackster.io: AI Robot Projects</p></li><li><p>GitHub: Computer Vision Projects</p></li><li><p>GitHub: OpenCV Emotion Recognition Projects</p></li><li><p>Hackaday: Interactive Robot Projects</p></li><li><p>Arduino: Sensor and Servo Control Projects</p></li><li><p>Raspberry Pi: Camera and Computer Vision Projects</p></li><li><p>Raspberry Pi: AI Robot Projects</p></li><li><p>Adafruit: Servo Motor and LED Projects</p></li><li><p>Speech Recognition Robot Projects</p></li><li><p>3D-Printed Interactive Robot Projects</p></li></ul><h1>COMPONENTS AND SUB COMPONENTS NEEDED</h1>
<html>
<body>
<!--StartFragment--><html><head></head><body>
# COMPONENTS AND SUB COMPONENTS NEEDED

| **SL NO** | **Electronics** | **Mechanical** | **Working Mechanism Identified** | **Links** |
| --------- | --------------- | -------------- | -------------------------------- | --------- |
| 1 | Microcontroller | — | Processes the input from sensors and controls the bot's output devices. | [GitHub](https://github.com/heyangli0304/RobotFace) |
| 2 | Camera Module | — | Captures the user's facial expression for emotion detection. | [GitHub](https://github.com/HBC-Tech-coder/RobotFacialEmo) |
| 3 | Microphone | — | Detects the user's voice and provides voice input to the processing unit. | [GitHub](https://github.com/HBC-Tech-coder/RobotFacialEmo) |
| 4 | Servo Motor ×2 | — | Converts electrical control signals into controlled mechanical movement of the bot. | [Adafruit](https://learn.adafruit.com/adafruit-arduino-lesson-14-servo-motors) |
| 5 | RGB LED / LED Eyes | — | Indicates the detected emotion using different LED colours. | [Adafruit](https://learn.adafruit.com/) |
| 6 | Speaker / Buzzer | — | Produces an audio response according to the detected emotion. | [GitHub](https://github.com/heyangli0304/RobotFace) |
| 7 | Push Button | — | Provides manual input for additional user interaction. | [Arduino](https://www.arduino.cc/) |
| 8 | Battery | — | Provides electrical power to the controller, sensors, servos and LEDs. | [Adafruit](https://learn.adafruit.com/) |
| 9 | Resistors / LED Driver | — | Controls and limits the current supplied to the LED system. | [Adafruit](https://learn.adafruit.com/) |
| 10 | Wires, Switch & Connectors | — | Provides electrical interconnection and power switching. | [Arduino](https://www.arduino.cc/) |
| 11 | — | Bot Body | Provides the main structural support for the electronic and mechanical components. | [GitHub](https://github.com/heyangli0304/RobotFace) |
| 12 | — | Servo Mount | Holds the servo motor securely in the required position. | [GitHub](https://github.com/brpat07/Face-Detection-and-Tracking) |
| 13 | — | Hinges | Provides rotational movement for the movable sections of the bot. | [GitHub](https://github.com/brpat07/Face-Detection-and-Tracking) |
| 14 | — | Linkage Rod | Transfers the rotary motion of the servo motor to the movable bot mechanism. | [Adafruit](https://learn.adafruit.com/adafruit-arduino-lesson-14-servo-motors) |
| 15 | — | Servo Horn | Connects the servo shaft to the linkage mechanism and transfers motor movement. | [Adafruit](https://learn.adafruit.com/adafruit-arduino-lesson-14-servo-motors) |

**LINKS:**

- [RobotFace – Facial Emotion Recognition and Robotic Head](https://github.com/heyangli0304/RobotFace)
- [Robot Facial Emotion Recognition](https://github.com/HBC-Tech-coder/RobotFacialEmo)
- [Arduino Servo Motor Tutorial](https://learn.adafruit.com/adafruit-arduino-lesson-14-servo-motors)
- [Face Detection and Servo Tracking](https://github.com/brpat07/Face-Detection-and-Tracking)
- [Adafruit Servo Guide](https://learn.adafruit.com/using-servos-with-circuitpython/arduino)


LINKS:

Ashish,1915

https://youtu.be/3rGIEzM4D_k?si=GxnAIkyCswkqzmqm

https://youtu.be/77u4jUk-1_k?si=Byw1F0TCpp5JLhuJ

https://youtu.be/poIPrfqyqEY?si=m9PfejQHMWVN4tfM

https://youtu.be/accPmo4mCP8?si=2bk79Ff-MVGSGqvp

https://youtu.be/OqPPdUGt69A?si=_NtmDAfb5q3u9Y8H

https://youtube.com/shorts/tqMHZ3PrrZI?si=lKNzjCf8FMQbSAz6

https://youtube.com/shorts/VgDUcNNQA3A?si=zXOu8_ChqKc22_4q

https://youtu.be/YTMtQcQYNIA?si=7M1_fV9EVphAiXNZ

https://youtu.be/px2hdZJLC3A?si=tBuck53Lv5AqZ9SS

https://youtu.be/Ufg-pupzag0?si=Q5W2S-nzJlUxI8NJ


Sanjata , 1947

https://youtu.be/7J9GLTyKoxc?si=Y5EnQoNJpENATLlZ

https://youtu.be/KSBFhaV4YTY?si=XipsNpi42LCSK4gK

https://youtu.be/NVCE7JR0FCQ?si=bSBYVU12x5hpjNYU

https://youtu.be/lWnlJzvybIs?si=4EZdbB94SalbNCUF

https://youtu.be/QfTsPUPBTLQ?si=-nzomm7yLQvfIzFG

https://youtube.com/shorts/nNGcV0jPGdE?si=9Axy56DPnUW0LdMd

https://youtu.be/irCrtlvU8NI?si=dnNPePq4oVcdVZfo

https://youtu.be/60ch5FFG5nI?si=WANPw1YEeCWflVMd


Akshay , 1966

https://youtube.com/shorts/9VGf4_eyifM?si=eqPQ3RZW8wgYsgiK

https://youtube.com/shorts/ejHmpcbf4PA?si=TvcXjD6cRq6LjGI1

https://youtube.com/shorts/V4oS3tawQY4?si=TfzcYwtXQuFc7xeC

https://youtube.com/shorts/jdJ1Mo5SWgs?si=5BiRceDRPgO_PUSG

https://youtube.com/shorts/_pvM_-aGsdk?si=5_TLqFhNYulZsP36

https://youtube.com/shorts/ARHM2iDbWIY?si=-xe6Rw3X3s0JzG1V

https://youtu.be/4xEqbry2gFk?si=gMd5mw0v1dxTVwuJ

https://youtube.com/shorts/qdv5uDvyOnQ?si=gE1PuaxSj0C9sprJ

https://youtube.com/shorts/joFqbWUDtT0?si=sXjhb9JCQYLB2EMM

https://youtube.com/shorts/X7UvcmcssPU?si=ej3NTKhBq_B3Ar3v
