# STM32 Embedded Projects

A workspace for STM32 embedded software development.

## Development environment

- MCU platform: STM32
- IDE: Keil MDK
- Primary language: C
- Secondary language: C++ when appropriate

## Engineering principles

- Modular, maintainable architecture
- Detailed comments for critical logic; concise comments for routine code
- Balance performance, memory usage, reliability, and maintainability
- Verify builds and distinguish software checks from physical hardware tests

## Suggested directory structure

- `BSP/` — board support and hardware abstraction
- `Drivers/` — peripheral and device drivers
- `Applications/` — application logic
- `Algorithms/` — signal processing and control algorithms
- `Documents/` — design notes, datasheets, and project documentation
- `Tests/` — test plans, test code, and validation records

## Project workflow

1. Define requirements and constraints.
2. Discuss and approve the technical design.
3. Implement modular code.
4. Build and test in Keil MDK.
5. Validate on target hardware.
6. Record results and optimization decisions.
