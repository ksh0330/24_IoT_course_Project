# Smart Access Control System with Digital Guestbook (2023)

This is a university IoT project that implements a smart access control system for restricted areas, featuring a digital guestbook function.

---

## 🚀 Key Features

-   **Access Control**: Manages and logs entries into a restricted area using an RFID reader and Arduino board.
-   **Digital Guestbook**: Allows authorized visitors to leave a digital message using a keypad.
-   **Real-time Monitoring**: Provides status updates and logs via an LCD display.

---

## 🛠️ Hardware & Software Requirements

### Hardware Components
-   Arduino Uno
-   RFID Reader (RC522)
-   Servo Motor (SG90) -> GATEMANWIDE(WV-10 Series)
-   LCD 1602 Display (with I2C module)
-   4x4 Matrix Keypad
-   Jumper wires, breadboard, etc.

### Software
-   [Arduino IDE](https://www.arduino.cc/en/software)
-   Required Libraries: `MFRC522.h`, `LiquidCrystal_I2C.h`, `Keypad.h`, `Servo.h`

---

## 🔧 Setup & Installation

1.  **Assemble the Circuit**: Connect all hardware components according to the circuit diagram provided in the `/3_Media` folder.
2.  **Install Libraries**: Open the Arduino IDE, go to `Sketch > Include Library > Manage Libraries...`, and install the required libraries listed above.
3.  **Upload the Code**: Open the `1_Source_Code/Smart_Door_System.ino` file, select your board and port, and upload the sketch.

---

## 🎥 Demo Video

You can watch a full demonstration of the project on YouTube.

[![Project Demo Video](https://img.youtube.com/vi/nH1MgD1peMQ/0.jpg)](https://www.youtube.com/watch?v=nH1MgD1peMQ)

---

## 📂 Repository Structure
-   **/1_Source_Code**: Contains the main Arduino sketch (`.ino`) file.
-   **/2_Documents**: Includes the project plan and final report.
-   **/3_Media**: Contains visual assets like the circuit diagram and algorithm flowchart.
-   **/utils**: Includes utility scripts for testing individual components like the RFID reader.