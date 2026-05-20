# Developer Wiki: Essential Project Structure & File Guide

Welcome to the development wiki for the STM32WL LoRaWAN project. This guide maps out the critical files and directories within the firmware structure, based on the **STM32CubeWL LoRaWAN_End_Node** example for the **NUCLEO-STM32WL55JC1** development board. 

Understanding this layout is key to navigating the codebase efficiently and leveraging the built-in Task Sequencer for power-optimized application development.

---

## 📂 Core Application Architecture (`Core/`)

The `Core` directory contains the foundational hardware initialization, peripheral interfaces, low-power configuration, and system-wide settings.

### 📄 `Core/Src/main.c`
This is the primary entry point of the application. In this architecture, you can generally **avoid modifying this file**. Hardware initialization and basic configurations are generated here, but the application lifecycle and execution flow are entirely delegated to and managed by the central Task Sequencer.

### 📄 `Core/Src/..._if.c` (Peripheral Interface Files)
These files act as the dedicated abstraction layer and interface for the microcontroller hardware peripherals (such as `adc_if.c`, `usart_if.c`, etc.). They are highly important when you need to execute specific operations tied to hardware events:
* **Interrupt Handling:** If you need to trigger a specific behavior on peripheral events, such as UART receive (RX) or transmit (TX) interrupts, you should implement or modify the logic inside the corresponding interface file (e.g., `usart_if.c`), where the callback functions are already established.
* **Sequencer Integration:** Instead of performing heavy processing directly inside the Interrupt Service Routine (ISR), use these files to signal or register a task to the Task Sequencer.

### 📄 `Core/Src/stm32_lpm_if.c` (Low Power Manager Interface)
This interface file controls the transition states between active, sleep, and deep-stop modes, which are critical for battery-powered LoRaWAN applications.
* **Peripheral Restoration:** You can modify the entry and exit functions in this file to manage hardware states during power transitions. For example, if a peripheral or its clocks are completely shut off during `STOP2` mode to save energy, you can reinitialize and reconfigure that specific peripheral inside the wakeup function here.

### 📄 `Core/Inc/sys_conf.h` (System Configuration)
A central header file used to configure compile-time flags regarding the general behavior and operation of the base example. Key configurations include:
* Enabling or disabling deep low-power states (such as `STOP2` mode).
* Enabling or disabling the hardware debugger (`DEBUG_ON`), which is essential for troubleshooting or maximizing power efficiency in production.

### 📄 `Core/Inc/utilities_def.h` (System Utilities Definitions)
This file is critical for coordinating application flow with the background operating architecture.
* **Task Bitmasks:** Every asynchronous operation or event loop you wish to add to the application execution routine must have its unique bitmask ID defined here. This allows the Task Sequencer to identify, prioritize, and execute your custom application routines.

---

## 📡 LoRaWAN Stack & Application Layer (`LoRaWAN/`)

The `LoRaWAN` directory contains the configuration, credentials, and application-specific logic that governs network behavior and data transmission.

### 📄 `LoRaWAN/App/lora_app.c`
This is the **most important file** in the entire repository. This is the main orchestrator where the complete application lifecycle, data payload generation, and network behavior are managed.
* **Initialization & Event Management:** It contains the main LoRaWAN initialization sequence, manages hardware timers, and handles critical network event callbacks such as timer expiration routines (`OnTxTimerEvent`, `OnRxTimerEvent`).
* **Data Transmission:** The `SendTxData` function, which formats and queues outgoing sensor data or payloads, resides here.
* **Sequencer-Driven Execution:** It is fundamental to remember that you will rarely see a direct, synchronous invocation of an application function. Instead, functions, transmissions, and processing events are inserted into the Task Sequencer stack as specific tasks to be executed when the MCU is awake and ready.
* **Custom Customization:** This is where you should implement your custom timers, data sensing functions, or application loops, associating them with the respective bitmask IDs you declared in `utilities_def.h`.

### 📄 `LoRaWAN/App/se-identity.h` (Secure Element Identity)
This header file is dedicated to credentials, commissioning parameters, and security keys.
* **Network Authentication:** All necessary cryptographic keys required for joining and communicating with a LoRaWAN network (such as `AppEui`, `DevEui`, `AppKey` for OTAA activation, or `NwkSKey`, `AppSKey` for ABP activation) are explicitly defined in this file. Keeping this separate ensures straightforward firmware provisioning across multiple devices.

---

## 🔄 The Task Sequencer
As highlighted throughout these essential files, this codebase relies heavily on a non-preemptive task sequencer rather than a traditional bare-metal infinite loop or a full RTOS. Please refer to the dedicated **Task Sequencer Wiki Page** to learn how to properly register, schedule, and execute tasks without disrupting the low-power constraints of the STM32WL series.