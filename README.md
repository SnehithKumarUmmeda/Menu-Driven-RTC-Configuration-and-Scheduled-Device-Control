# Menu-Driven RTC Configuration and Scheduled Device Control System

## Project Overview

The Menu-Driven RTC Configuration and Scheduled Device Control System is an embedded automation project developed using the LPC2148 microcontroller.

The system allows users to configure Real-Time Clock (RTC) settings and define device ON/OFF schedules through a 4×4 matrix keypad and a 16×2 LCD.

Based on the user-defined schedule, the microcontroller automatically controls the device operation.

An LED is used to indicate the ON/OFF status of the controlled device.
## Aim

To develop a menu-driven RTC configuration and scheduled device control system using the LPC2148 microcontroller.

## Objectives

1. Display the current date and time on a 16×2 LCD.
2. Allow users to modify RTC settings using a 4×4 matrix keypad.
3. Provide functionality to configure device ON and OFF times.
4. Automatically control a device according to the configured schedule.
5. Validate RTC and scheduling inputs to prevent invalid configurations.

## Hardware Requirements

- LPC2148 Microcontroller
- 16×2 LCD Display
- 4×4 Matrix Keypad
- LED
- Configuration Switch
- USB-to-UART Converter / DB-9 Cable

## Software Requirements

- Embedded C Programming
- Keil µVision IDE
- Flash Magic

## Project Workflow

### 1. System Initialization

At startup, the LPC2148 initializes the RTC, LCD, keypad, configuration switch, and device output. The device remains OFF until a valid RTC time and operating schedule are available.

### 2. RTC Display

The RTC maintains the current time, day, and date. The controller periodically reads the RTC information and displays it on the LCD.

### 3. Menu-Driven Configuration

Pressing the dedicated configuration switch activates the menu interface.

The LCD displays three options:

- Edit RTC
- Edit Device ON/OFF Times
- Exit

The configuration switch is connected to an external interrupt input. The interrupt service routine only records the configuration request, while the main program handles menu navigation and keypad interaction.

### 4. RTC Configuration

The user can modify:

- Hour
- Minute
- Second
- Day
- Date
- Month
- Year

The controller validates the entered values, including the number of days in each month and leap-year conditions, before updating the RTC.

### 5. Device Schedule Configuration

The user can configure device activation and deactivation times through the keypad.

The system validates the entered times before accepting the schedule.

- ON time is inclusive.
- OFF time is exclusive.
- Identical ON and OFF times are rejected.
- Overnight schedules are supported.

Example:

| Parameter | Time |
|---|---|
| Device ON | 09:00:00 |
| Device OFF | 17:00:00 |

The device operates from 09:00:00 until just before 17:00:00.

Overnight scheduling is also supported. For example, a schedule from 22:00:00 to 06:00:00 operates across midnight.

### 6. Automatic Device Control

The controller continuously compares the current RTC time with the configured operating schedule.

- When the ON time is reached, the LED turns ON.
- When the OFF time is reached, the LED turns OFF.
- Outside the scheduled operating period, the LED remains OFF.

The schedule repeats daily.
## Key Features

- Menu-driven user interface
- RTC configuration through a 4×4 keypad
- Real-time clock display on LCD
- Configurable device ON/OFF scheduling
- Automatic device control
- Input validation
- Leap-year and date validation
- Overnight scheduling support
- External interrupt-based configuration request

## Applications

- Home automation
- Scheduled lighting systems
- Industrial equipment scheduling
- Automatic appliance control
- Time-based embedded automation

## Future Enhancements

- EEPROM-based schedule storage
- Multiple device scheduling
- Relay-based AC appliance control
- User-configurable weekly schedules
- Password-protected configuration

## Technologies Used

| Component | Technology |

| Microcontroller | LPC2148 |
| Programming Language | Embedded C |
| Display | 16×2 LCD |
| Input | 4×4 Matrix Keypad |
| Timing | Internal RTC |
| IDE | Keil µVision |
| Programming Tool | Flash Magic |

## Author

Snehith Kumar

Embedded Systems | LPC2148 | Embedded C




- Embedded C Programming
- Keil µVision IDE
- Flash Magic
