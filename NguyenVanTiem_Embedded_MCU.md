# Nguyen Van Tiem

**Embedded Software Engineer**

Hanoi, Vietnam · nguyentiem21101998@gmail.com · 0355 180 555

---

## Professional Summary

> **5+ years** of experience in embedded systems and IoT software development with US and European companies. Experienced in risk management, code review, and cross-functional team collaboration.

---

## Technical Expertise

| Category | Details |
|---|---|
| **Programming Languages** | C, C++, Python, Java, Kotlin, Bash |
| **Microcontrollers** | ESP32, STM32, Nordic nRF52, Silicon Labs, Renesas, Toshiba, ABOV, AVR |
| **Wireless Technologies** | Bluetooth, OpenThread, Zigbee, Z-Wave, Sidewalk, Wi-Fi, Cellular |
| **Protocols** | MQTT, WebSocket, HTTP, BLE, Matter over Thread, 2G/4G (3GPP standards) |
| **Peripherals** | UART, I2C, SPI, CAN, ADC, DAC, DMA, Timer, PWM |
| **ARM Cortex** | SysTick, NVIC, TrustZone, MPU |
| **Embedded OS** | ZephyrOS, FreeRTOS, Linux |
| **GUI & Middleware** | LVGL, LittleFS, FATFS, Edge Impulse (TinyML) |
| **Coding Standards** | MISRA C |
| **IDEs** | Keil, IAR, Simplicity Studio 5, STM32CubeIDE, e² studio, Arduino IDE, Eclipse |
| **Toolchains / Compilers** | GCC ARM, ESP-IDF, nRF Connect SDK |
| **Build Tools** | Make, Ninja, CMake |
| **Debuggers** | IAR, STM32CubeIDE, Ozone Debugger, Logic Analyzer |
| **VCS & Tools** | Git (GitHub/GitLab), SVN, Jira, Docker, Linux |
| **Algorithms & Data Structures** | BFS, DFS, Backtracking, Heap, Stack, Queue, Tree, Trie, Priority Queue, Hash Map |
| **Spoken Languages** | English (Reading technical documentation, basic communication) |

---

## Professional Experience

### FPT Software — Embedded Developer

`04/2026 – Present`

**Project:** Developed firmware for a cellular modem management module in a smart meter, supporting both 2G and 4G network technologies.

**Role:** Tech Lead

- Produced software design documentation based on system requirements, including software architecture, data flow diagrams, sequence diagrams, state machines, and detailed flowcharts for each state.
- Proposed technical and algorithmic solutions and provided implementation guidance to team members.
- Reviewed code written by team members and provided technical feedback.
- Optimized RAM usage (including static RAM and stack memory) as well as Flash memory usage.
- Implemented automated code quality assurance pipelines on GitLab CI/CD, including static analysis and RAM/Flash KPI tracking.
- Implemented the modem FOTA (Firmware Over-The-Air) feature.
- Implemented UART DMA using the linked-list DMA mode on the STM32H573.
- Implemented the modem power control flow.

**Technical Environment**

- **MCU:** STM32H573
- **OS:** FreeRTOS
- **Document Management System:** Confluence
- **VCS:** GitLab, Jira
- **Languages:** C, C++, Python
- **IDE / Debugger:** Keil-C

### LGEDV — Main Embedded Developer

`04/2025 – 04/2026`

**Project:** Washing machine firmware for wash-only, towel-wash, wash & dry (Heat Pump), and rotary LCD knob display models.

**Role:** Developer

- Designed and implemented embedded GUI screens on a 240×320 TFT LCD display using LVGL for the rotary knob HMI, covering wash cycle (course) selection lists, cycle option configuration menus, and system settings (multi-language support), ensuring smooth navigation and efficient RAM/Flash utilization.
- Analyzed legacy code flows and designed new logic ensuring backward compatibility.
- Performed Black Box analysis to verify that the product met all functional requirements and operated in accordance with the Software Requirements Specification (SRS).
- Implemented a PWM timer-based audio playback module to generate notification melodies according to the Product Requirements Document (PRD), and developed drum light effects with configurable brightness levels.
- Developed an anti-vibration control algorithm for high-speed spin cycles using the BMI320 inertial sensor to detect and mitigate excessive vibration.
- Implemented automated testing and verified safety protection features (defense logic).
- Supported the QE team during testing and verification.
- Stored user configuration data in EEPROM and synchronized machine status to the server.
- Wrote and executed test cases before handover to the SQE team.
- Fixed bugs in legacy firmware versions and reviewed code for team members.

**Technical Environment**

- **MCUs:** ABOV, Toshiba, Renesas
- **GUI Library:** LVGL
- **Document Management System:** Colab
- **VCS:** SVN, GitLab, Jira
- **Languages:** C, Python
- **IDE / Debugger:** IAR, e² studio

### FPT Software — Embedded Developer

`12/2023 – 04/2025`

**Project:** Garage door with BLE, Wi-Fi & Matter wireless integration (ZephyrOS, nRF platform).

**Role:** Main Developer

- Defined device tree for custom board and performed board bring-up from schematics.
- Implemented OTA via BLE with custom external flash, and OTA for the motherboard via BLE & UART.
- Implemented ECDH security to establish a secure BLE channel and designed the BLE message protocol.
- Integrated FAT & LittleFS for user, door configuration, and log management.
- Ported Matter Door Lock & Window Covering profiles; launched Matter Hub on Raspberry Pi 4.
- Developed the RX8130CE RTC (I²C) driver and implemented a time-based scheduling engine to execute scheduled actions, such as automatic door opening and closing at predefined times.
- Integrated the NINA-W132 Wi-Fi module and implemented MQTT communication with AWS IoT Core for secure remote device monitoring and control.
- Optimized RAM/Flash usage; tuned mutex, queue, and buffer performance.

**Technical Environment**

- **Languages:** C, C++, Python, Bash, Makefile
- **OS:** ZephyrOS
- **Connectivity:** BLE, Matter, Wi-Fi
- **Platforms & Services:** Docker, Raspberry Pi, AWS IoT Core
- **Tools:** Jira, Git, nRF Connect, Ozone Debugger

### FPT Software — Embedded Engineer (R&D)

`10/2023 – 11/2023`

**Focus:** Nordic SDK, Zigbee, Sidewalk, Matter over Thread

- Studied Nordic SDK and implemented Zigbee switch/light clusters on a development board.
- Prototyped Matter Door Lock on Silicon Labs; launched Matter Hub on Raspberry Pi and laptop.
- Built bootloader and launched Linux on BeagleBone.
- Upgraded SDK and fixed issues in an existing door lock project.

**Technical Environment**

- **Languages:** C, C++
- **Connectivity:** Zigbee, Sidewalk, Matter/Thread
- **Tools:** Simplicity Studio, Docker, GitHub

### FPT Software — Embedded Engineer

`04/2023 – 09/2023`

**Project:** Door Lock with Z-Wave wireless technology.

**Role:** Developer

- Analyzed and optimized device power consumption.
- Mapped Z-Wave command classes to TLV format for customer integration.
- Set up Z-Sniffer and self-test tools for the Z-Wave certification process.

**Technical Environment**

- **Languages:** C, Python
- **Connectivity:** Z-Wave
- **OS:** RTOS
- **Tools:** Simplicity Studio, Ozone, Logic Analyzer

### Samsung Vietnam Mobile Centre — Android Developer

`04/2021 – 03/2023`

**Projects:** Samsung app maintenance, PDF reader app, automated testing app.

**Role:** Developer

- Maintained Samsung production applications.
- Developed a full-featured PDF reader application.
- Built an automated testing Android application.

**Technical Environment**

- **Languages:** Java, Kotlin
- **Platform:** Android SDK (Activity, Fragment, Service, BroadcastReceiver)
- **Libraries & Tools:** RxJava, SQLite, Design Patterns

---

## Personal Projects

### ESP32 Navigation Hub

Designed and developed a map-based embedded navigation display application on the ESP32 platform driving a 2.8-inch ST7789 TFT LCD (280×320) with LVGL 9.1. Built an interactive multi-screen GUI—including Home, Settings, and real-time Map/Navigation screens—with smooth screen transitions and responsive display rendering, and implemented a BLE Nordic UART Service (NUS) communication module for bidirectional data synchronization and control with a companion smartphone app.

### Smart Desk Clock — nRF52840

Designed and developed a smart desk clock product built on the Nordic nRF52840 MCU paired with a 240×240 circular GC9A01 TFT display. Architected and implemented a custom round-display GUI using LVGL featuring Home (time/status dashboard) and Settings screens tailored for circular ergonomics, and engineered a BLE communication module to automatically synchronize real-time clock data and calendar/event notifications from a paired smartphone.

### Secure Bootloader & DFU — STM32

Designed and implemented a secure bootloader for the STM32F103 using ECDSA with the NIST P-256 curve for firmware signing and signature verification, a dual-bank firmware update mechanism, and power-loss protection to ensure secure and reliable firmware updates.

### Crypto Library

Designed and implemented optimized cryptographic libraries for the STM32F103, including ECDSA over NIST P-256, X25519-based ECDH key agreement, and AES-128-GCM authenticated encryption, with a strong focus on execution speed, Flash footprint, and memory efficiency.

### Edge AI on ESP32

Developed an embedded TinyML application on the ESP32 using Edge Impulse to train, deploy, and run a machine learning model locally for motion classification based on MPU6050 IMU sensor data. Collected and labeled motion datasets, trained and optimized the model, and implemented real-time inference to classify left, right, up, down, and circular gestures.

### Keypad Driver — STM32U585

Implemented IQS7222B touch scanning and TCA8418 button LED control via I2C.

### Sensor Drivers via I2C

Developed drivers for MPU6050, LIS2, HTS221, and LPS22 with DMA peripheral communication on the STM32F411.

### OTA via BLE — nRF52840

Implemented Bluetooth OTA firmware updates using internal and external flash.

### NOR Flash Winbond 25Q64

Implemented an external flash driver via SPI for the STM32H532.

---

## Education

**B.Eng. in Computer Engineering** — 2016–2021

Hanoi University of Science and Technology (HUST), Vietnam

---

## Certifications

- **STP Level Pro** — Samsung Talent Programmer
- **SPCT** — LGEDV
