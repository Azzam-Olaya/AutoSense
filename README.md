# AutoSense – Vehicle Monitoring System 

## 📌 Overview

AutoSense is a C++ project designed to simulate an automotive monitoring and diagnostic system. It processes vehicle sensor data to monitor engine performance, detect abnormal conditions, and generate diagnostic alerts.

The project aims to demonstrate the application of C++ programming concepts in the automotive software development field.

## 🎯 Objectives

- Monitor vehicle parameters such as speed, engine temperature, RPM, and battery voltage.
- Process and analyze sensor data from CSV files.
- Detect abnormal vehicle conditions.
- Generate alerts based on predefined diagnostic rules.
- Store monitoring and diagnostic results.
- Provide basic vehicle performance statistics.

## ⚙️ Technologies & Concepts

- **Language:** C++
- **Programming:** Object-Oriented Programming (OOP)
- **Data Structures:** STL (Vector, Map, Queue)
- **File Handling:** CSV reading and writing
- **Error Handling:** Exception Handling
- **Build System:** CMake
- **Version Control:** Git & GitHub

## 📊 Monitored Parameters

| Parameter | Description |
|---|---|
| Speed | Vehicle speed (km/h) |
| Engine RPM | Engine rotational speed |
| Engine Temperature | Engine temperature (°C) |
| Coolant Temperature | Coolant temperature (°C) |
| Oil Pressure | Engine oil pressure |
| Battery Voltage | Battery voltage |
| Fuel Level | Remaining fuel percentage |
| Brake Temperature | Brake temperature (°C) |

## 🚨 Diagnostic System

The application identifies abnormal sensor values and classifies vehicle conditions into:

- Normal
- Warning
- Critical

## 📁 Project Structure

```text
AutoSense/
├── include/
├── src/
├── data/
│   └── sensor_data.csv
├── tests/
├── CMakeLists.txt
└── README.md
```

## ⚠️ Disclaimer

This project is an educational software simulation. It does not connect to a real vehicle or replace professional automotive diagnostic systems.

## 👩‍💻 Author

Developed as a C++ learning project focused on automotive software development.
