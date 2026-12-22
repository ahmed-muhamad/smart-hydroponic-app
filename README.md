# SMART Hydroponic: Mobile Monitoring and Control App

A Flutter app for monitoring and controlling a small hydroponic growing system. It shows live sensor readings, lets the user switch pumps, lights and fans manually or automatically, raises alerts when readings leave configurable thresholds, and keeps a history for analysis. Firebase connects the app to the hardware, which is simulated in Python, and SQLite keeps the app usable offline.

| | |
|---|---|
| Course | CSE431 Mobile Programming, Ain Shams University |
| Term | Fall 2025 |
| Stack | Flutter / Dart, Provider (MVVM), Firebase Authentication and Realtime Database, SQLite, Python (hardware simulator) |
| Type | Team project, 4 members |
| Demo | [Video walkthrough](https://youtu.be/tjGkuNXZmfE) |

## Features

- Sign-in, registration and password recovery with Firebase Authentication
- Dashboard with system status, quick statistics and the current operating mode
- Live monitoring of temperature, humidity, pH, TDS, light intensity and water level, with abnormal readings highlighted
- Control panel for pumps, grow lights and fans, in manual or automatic mode
- Configurable thresholds that drive automation and alerts
- Alerts screen with severity filters, and push notifications on Critical and Warning channels
- Analytics and history screen with charts, trends and averages per sensor
- Voice features: spoken readings and status (text-to-speech) and voice commands such as "Check temperature" or "Turn on pump" (speech recognition)

## Architecture

```
Flutter app (MVVM)                 Firebase                    Simulated hardware
Views ── ViewModels ── Services ◄──► Realtime Database ◄──────► app.py
                  │                 Authentication              sensor readings out,
                  └── Repository                                actuator commands in
                        └── SQLite (DAOs) for offline history, alerts and settings
```

- **Views and ViewModels.** Each screen (splash, auth, dashboard, control panel, sensor monitoring, alerts, analytics, settings) has its own ViewModel; Provider handles state and dependency injection.
- **Services.** Authentication, sensor, control, dashboard, notification and voice services wrap Firebase and the device APIs.
- **Data layer.** `db_helper.dart` creates the SQLite schema; DAOs for sensor readings, alerts and settings handle persistence, and `SensorRepository` keeps SQLite and Firebase consistent, falling back to local data when the network is unavailable.
- **Hardware simulator.** A Python script generates realistic sensor values, pushes them to Firebase, and applies the actuator commands that the app writes back, so the whole system can be tested end to end without physical hardware.

## Testing

Unit, widget and integration tests, run by a cross-platform script that detects devices, runs the selected suites and writes an HTML summary of passed, failed and skipped tests.

## My contribution

UI screens, ViewModels, models and services, and the data and persistence layer: the SQLite database helper, the DAOs for sensor readings, alerts and settings, and the repository that synchronises local storage with Firebase.

## Note on the source code

This repository documents the project. The application source code is not included; the design, screens, code structure and test plan are described in full in the reports below, and the demo video shows the working app.

## Documentation

- [Final project report](docs/project-report.pdf): survey of similar apps, architecture, screens, database design, code walkthrough, quality features and testing
- [Milestone 1: UI design](docs/milestone-1.pdf): design of every screen

## Team

Ahmed Ehab El-Baramony, Ahmed Mohamed Mostafa, Omar Tamer, Hesham El-Afandi.
