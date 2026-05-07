![](./img/previewEN.png)

# ESP32 RTOS-Based Monitoring System

Since I'm going to use the code for my bachelor's project, the code can't be shared yet.

**Watch the project videos on YouTube:**

🇺🇦 [Ukrainian version](https://youtu.be/4quj3FdGvd0)
🇬🇧 [English version](https://youtu.be/xrv6Or3rX2I)

### Overview

This project presents a prototype architecture for a modular and scalable embedded monitoring system based on the ESP32 and FreeRTOS.

Unlike conventional single-loop firmware designs, the system adopts a task-oriented architecture with centralized state management, enabling flexible extension and structured real-time behavior.

The goal is not only to read sensor data, but to explore how embedded systems can be designed for scalability, maintainability, and future IoT integration.

![System Architecture](./img/prototype.jpg)


### Motivation

Typical microcontroller-based monitoring systems rely on tightly coupled logic and sequential execution, which limits scalability and maintainability.

This project investigates an alternative approach:
- separation of functionality into independent tasks
- structured inter-task communication
- centralized system state evaluation

It serves as a foundation for future distributed and wireless monitoring systems.

### System Architecture

The system is implemented using FreeRTOS and consists of four main tasks:
- `temperature_task` – periodic temperature acquisition
- `current_task` – periodic current measurement
- `control_task` – centralized processing and decision-making
- `led_task` – system state visualization

![System Architecture](./img/system-monitoring-graph.png)

##### Data flow

1. Sensor tasks periodically acquire data (every ~5 seconds)
2. Data is sent to a **shared queue**
3. `control_task` processes incoming data and evaluates thresholds
4. System state is updated using an **event group**
5. `led_task` reflects the current system state

This design ensures:
- clear separation of responsibilities
- reduced coupling between modules
- predictable and maintainable behavior

### State Management

System states are determined centrally in the `control_task`:

- **Normal** – all parameters within safe range
- **Warning** – non-critical threshold exceeded
- **Fault** – critical threshold exceeded

| State   | LED Color | Condition                                |
| ------- | --------- | ---------------------------------------- |
| Normal  | 🟢 Green  | All values within safe range             |
| Warning | 🟡 Yellow | Threshold exceeded (e.g. >25°C)          |
| Fault   | 🔴 Red    | Critical threshold exceeded (e.g. >30°C) |

In case of multiple conditions, **the most critical state has priority**.

A key design feature:

> The system does not automatically reset from warning/fault to normal.

Instead:
- state persists until user acknowledgment (button interrupt)
- after reset, the system immediately reflects the current sensor state

This behavior improves **event visibility and safety awareness**.

### Inter-Task Communication

The system uses:
**Queue (shared)**: for transmitting sensor data
**Event Group**: for centralized state representation
**Interrupt (ISR)**: for immediate user input handling

Compared to global-variable-based designs, this approach:
- improves modularity
- reduces side effects
- aligns with real-time system design principles

### Sensor Implementation
- **DS18B20 (One-Wire)**:
A custom partial driver was implemented due to compatibility issues with existing libraries.
This required handling **timing-sensitive communication at the protocol level**.
- **ACS712 (Analog)**:
Signal stabilization and averaging (100 samples) were used to reduce noise.
Observed inaccuracies are attributed to **voltage mismatch (5V sensor in 3.3V system)**.

### Limitations
- The system is **modular but not yet plug-and-play scalable**
- Adding new sensors currently requires code modification
- No performance evaluation (latency, memory usage) has been conducted
- Hardware limitations affect measurement accuracy

These limitations define clear directions for future work.


### Future Work (my thesis objectives)

- Wireless communication (Wi-Fi, HTTP/MQTT)
- Multi-node ESP32 monitoring system
- Backend + frontend visualization
- Data logging and remote alerts
- Hardware-level signal conditioning improvements

### Contribution

> The main contribution of this project is the design and implementation of a **modular RTOS-based architecture for embedded monitoring systems**, emphasizing structured communication, centralized control, and extensibility.

The system was **fully designed and implemented independently**, excluding standard platform libraries.

### Software Structure
```bash
.
├── CMakeLists.txt
├── README.md
├── components
│   ├── button
│   │   ├── CMakeLists.txt
│   │   ├── button.c
│   │   └── include
│   │       └── button.h
│   ├── common
│   │   ├── CMakeLists.txt
│   │   └── include
│   │       ├── app_config.h
│   │       ├── app_events.h
│   │       └── app_sensors.h
│   ├── control
│   │   ├── CMakeLists.txt
│   │   ├── control.c
│   │   └── include
│   │       └── control.h
│   ├── current
│   │   ├── CMakeLists.txt
│   │   ├── current.c
│   │   └── include
│   │       └── current.h
│   ├── led
│   │   ├── CMakeLists.txt
│   │   ├── include
│   │   │   └── led.h
│   │   └── led.c
│   └── temperature
│       ├── CMakeLists.txt
│       ├── include
│       │   └── temperature.h
│       └── temperature.c
├── include
│   └── README
├── lib
│   └── README
└── src
    ├── CMakeLists.txt
    └── main.c
```