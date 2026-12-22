## Example Project Demonstration Using The Drivers in this Repo

### HC-SR04 Ultrasonic Distance Measurement & Proximity Alarm

A demonstration of the integrated STM32F401RE application running on physical hardware.

[![STM32F401RE Ultrasonic Distance Measurement Demonstration](https://img.youtube.com/vi/Wgn61qhm3fI/hqdefault.jpg)](https://www.youtube.com/shorts/Wgn61qhm3fI)

***Click the image to watch the hardware demonstration.***

The demonstration showcases the ultrasonic ranging system operating with the STM32F401RE, combining custom peripheral drivers for signal measurement, distance calculation, LCD output, and proximity alert functionality.

The application brings together several independently developed drivers into a single embedded system, demonstrating practical hardware-software integration and register-level firmware development.

# STM32F401RE Bare-Metal Peripheral Drivers & Embedded Systems Development

A collection of custom **bare-metal peripheral drivers and hardware integration projects** developed for the STM32F401RE microcontroller using C and STM32CubeIDE.

This repository demonstrates low-level embedded firmware development through direct manipulation of STM32 peripheral registers, custom driver implementation, and practical hardware validation. Rather than relying on the STM32 Hardware Abstraction Layer (HAL), peripheral functionality is configured and controlled through register-level programming, providing direct insight into microcontroller architecture, peripheral operation, and embedded hardware-software integration.

The projects cover fundamental microcontroller peripherals, hardware timers, serial communication, analog acquisition, and external device interfacing, with individual applications demonstrating their operation on physical hardware.

## Technical Overview

| Category | Technologies |
|---|---|
| Microcontroller | STM32F401RE |
| Architecture | ARM Cortex-M4 |
| Development Board | ST NUCLEO-F401RE |
| Programming Language | C |
| Development Environment | STM32CubeIDE |
| Firmware Approach | Bare-metal, register-level programming |
| Device Definitions | ARM CMSIS |
| Communication | UART, I²C |
| Peripherals | GPIO, ADC, SysTick, General-purpose timers |
| Hardware Interfaces | HC-SR04 ultrasonic sensor, I²C character LCD |

## Implemented Peripheral Drivers

### GPIO – General-Purpose Input/Output

Custom GPIO driver providing configurable digital input and output functionality through direct register access.

Implemented functionality includes:
- GPIO peripheral clock configuration.
- Pin direction and mode configuration.
- Digital input state reading.
- Digital output control and toggling.
- Atomic output bit manipulation through the GPIO bit set/reset register (BSRR).

### UART – Serial Communication

Custom USART driver for configuring and implementing asynchronous serial communication.

Implemented functionality includes:
- USART peripheral initialization.
- Baud-rate configuration.
- Transmitter and receiver configuration.
- Character transmission and reception.
- String transmission for serial debugging and application output.

Demonstrated through serial communication with a host computer and UART-controlled GPIO applications.

### ADC – Analog-to-Digital Conversion

Register-level ADC1 driver for configuring analog input acquisition and retrieving conversion results.

Implemented functionality includes:
- ADC peripheral configuration.
- Channel and conversion sequence configuration.
- Single-conversion operation.
- Continuous-conversion operation.
- Conversion completion monitoring and digital result retrieval.

ADC measurements are transmitted over UART for monitoring and debugging.

### I²C – Inter-Integrated Circuit

Custom I²C driver implementing the communication sequence required to interface with external devices.

Implemented functionality includes:
- I²C peripheral initialization.
- Start and stop condition generation.
- Slave addressing.
- Data transmission.
- Burst data transmission.

An I²C character LCD is integrated as a practical demonstration of external peripheral communication.

### Hardware Timers

Custom general-purpose timer driver covering multiple operating modes of the STM32 timer peripherals.

Implemented functionality includes:
- Timer initialization and configuration.
- Prescaler and auto-reload configuration.
- Counter operation and timing delays.
- Input capture for measuring external signal transitions.
- Output compare configuration.
- PWM generation and duty-cycle configuration.
- Capture/compare interrupt enable and disable.
- Interrupt flag management.
- Timer event generation and counter readback.

These capabilities are demonstrated through standalone timer experiments and an ultrasonic ranging application.

### SysTick

Custom SysTick-based timing functionality for generating millisecond delays.

Implemented using the Cortex-M SysTick timer, providing a basic timing mechanism for application-level delays and peripheral interfacing.

## Hardware Integration & Demonstration Projects

### HC-SR04 Ultrasonic Distance Measurement

A hardware integration project combining multiple custom drivers to implement an ultrasonic distance measurement application.

The STM32 generates the trigger signal for the HC-SR04 sensor and measures the returning echo pulse using timer input capture.

Key implementation details:
- GPIO-based trigger signal generation.
- Timer input capture for measuring echo pulse duration.
- Rising-edge and falling-edge capture handling.
- Interrupt-driven capture processing.
- Distance calculation from the measured pulse duration.
- UART output for measurement monitoring.
- I²C LCD integration for displaying measurements.
- PWM-controlled buzzer activation based on measured distance.

This project demonstrates the integration of multiple independently developed peripheral drivers into a functional embedded application.

### I²C Character LCD Interface

Implementation of an I²C-based character LCD interface using the custom I²C driver.

Includes LCD initialization, command transmission, and character string output. The current implementation has a known limitation with second-row display operation.

### Timer Input Capture & PWM Experiments

Standalone timer applications demonstrating different timer operating modes.

Includes:
- Timer-based counter and delay operation.
- Input capture for measuring external signal transitions.
- Output compare configuration.
- PWM signal generation.
- UART-based monitoring of timer values.

### ADC Acquisition & UART Monitoring

Demonstrates analog signal acquisition using ADC1, with conversion results transmitted through UART.

Includes both single and continuous conversion examples.

### GPIO Control & UART Interaction

Demonstrates digital input and output operations using the onboard NUCLEO-F401RE LED and pushbutton.

Also includes UART-controlled LED operation, providing a simple example of integrating serial communication with GPIO control.

## Repository Organization

Each project is maintained as an independent STM32CubeIDE project, containing its own driver implementations, application code, and build configuration.

| Project | Primary Functionality |
|---|---|
| `STM32F401RE_GPIO_LIB` | GPIO configuration and digital I/O |
| `STM32F401RE_UART_LIB` | USART serial communication |
| `STM32F401RE_ADC1_LIB` | ADC1 analog acquisition |
| `STM32F401RE_I2C_LIB` | I²C communication and LCD interfacing |
| `STM32F401RE_SYSTICK_LIB` | SysTick timing and delays |
| `STM32F401RE_TIMERS_LIB` | Timer configuration, input capture and PWM |
| `STM32F401RE_HC_SR04_LIB` | Integrated ultrasonic ranging application |

The `Inc` and `Src` directories contain the respective driver interfaces and implementations. Common peripheral drivers are included in the projects where required.

## Development Approach

The primary focus of this repository is understanding and implementing embedded functionality at the hardware-register level.

Development involves:

- Working directly with STM32 peripheral and control registers.
- Configuring peripheral clocks, operating modes, and timing parameters.
- Implementing reusable C driver interfaces.
- Working with hardware interrupts and timer capture events.
- Integrating multiple peripherals into complete embedded applications.
- Validating firmware operation using physical hardware and serial debugging.
- Consulting MCU datasheets, reference manuals, and ARM architecture documentation to understand peripheral behaviour and implementation requirements.

The STM32 HAL is intentionally not used for peripheral implementation. CMSIS device headers provide the necessary register definitions and core-level support.

## Development Environment & Resources

**Hardware**
- [NUCLEO-F401RE Development Board](https://www.st.com/en/evaluation-tools/nucleo-f401re.html)
- HC-SR04 Ultrasonic Distance Sensor
- I²C Character LCD

**Software**
- STM32CubeIDE
- C
- ARM CMSIS device headers

**Technical Documentation**
- STM32F401RE Datasheet
- STM32F401RE Reference Manual
- ARM Cortex-M4 Generic User Guide

## Building & Running

1. Clone the repository.
2. Open STM32CubeIDE.
3. Import the desired project into the workspace.
4. Verify the CMSIS device and core header include paths.
5. Build the selected project.
6. Connect the NUCLEO-F401RE development board through its ST-LINK interface.
7. Flash and debug the application.

Each project is intended to be built and tested independently. External hardware demonstrations require the appropriate sensor or peripheral connections.

---

**Project Focus:** Bare-metal embedded C, STM32 register-level programming, peripheral driver development, hardware interfacing, timer-based measurement, interrupt handling, and embedded firmware validation.
