## Activity 1 – Functional Analysis

| No. | Functions from User Perspective | Functions from Designer Perspective |
|:---:|---|---|
| 1 | Unfasten | The bot should be automatic. |
| 2 | Fasten | It should operate on voice commands given by the user. |
| 3 | Speaking | The bot should unfasten when the command is **"OPEN BOT"**. |
| 4 | Respond quickly | The bot should fasten when the command is **"CLOSE BOT"**. |
| 5 | Lighting / LED indication | The bot should open and close with the help of servo motors. |
| 6 | Voice command | The response should be quick. |
| 7 | Detect voice | The visor movement can be optimized by controlling motor speed. |
| 8 | Change colour on command | The colour changes based on the emotion command. |
| 9 | Sensing | The motor moves the visor open or closed. |
| 10 | Demonstrate multiple functions | Auto-stop during obstructions. |
| 11 | Controlled movement | Power-saving function. |
| 12 | — | Convert user input into bot movement. |
| 13 | — | Process sensor signals. |

Activity - 2: Morphological Chart


<img width="819" height="298" alt="image" src="https://github.com/user-attachments/assets/a004f7f6-6b15-4289-8752-82ef4d14df7e" />



CONCEPT DESIGN

| Serial No. | **Subfunctions** | **Concept 1** | **Concept 2** | **Concept 3** | **Concept 4** |
|:---:|---|:---:|:---:|:---:|:---:|
| 1 | **Voice Command** | AI VC-02 | DF Robot Gravity | Raspberry Pi | ESP32 |
| 2 | **Colour Change** | TCRT5000 | DF Robot Husky Lens | 5mm RGB LED | WS2812B |
| 3 | **Faceplate Rotator** | SG90 | MG90 | NEMA 17 Stepper Motor | MG996R |
| 4 | **Power Supply** | 5V Regulated Battery | 4×AA Rechargeable NiMH | LM2596 DC-DC Buck Converter | 18650 Li-ion Battery |
| 5 | **Position Control** | MG90S | Arduino Nano | MPU6050 6-Axis IMU Sensor | ESP32 + MPU6050 |



Activity 3-Function Tree

<img width="1600" height="995" alt="Concept evaulation" src="https://github.com/user-attachments/assets/ded1106e-2089-40d8-8c83-e13b23f50312" />
