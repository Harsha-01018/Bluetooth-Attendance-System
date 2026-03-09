# Bluetooth Based Attendance System

This project implements a **Bluetooth-Based Attendance System** using an Arduino. A mobile phone sends a roll number through a Bluetooth terminal, which is received by the Arduino and verified using a database stored on an SD card. If the roll number matches a student record, attendance is marked and the student's name is displayed on an LCD.

## Components
- Arduino UNO R3  
- HC-05 Bluetooth Module  
- 16x2 LCD Display  
- Micro SD Card Reader Module  

## Working
1. User sends roll number through a Bluetooth terminal app.
2. Arduino receives the data via HC-05 module.
3. The system checks the roll number in a database stored on the SD card.
4. If matched, attendance is marked and the name is shown on the LCD.
5. If already marked or invalid, the system displays a corresponding message.

## Features
- Wireless attendance marking using Bluetooth  
- Local database storage using SD card  
- Real-time display of results on LCD  

## Future Improvements
- Use advanced Bluetooth modules like **HM-10** for better authentication and signal-based detection.
