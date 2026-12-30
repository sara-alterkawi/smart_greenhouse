# Smart Greenhouse

Firmware in C for the Arduino Due (SAM3X8E, ARM Cortex-M3) that monitors temperature and light in a model greenhouse.
Built in a group of two in the course *Computer Systems Engineering I* at Halmstad University.

## What it does

- **Temperature.** Reads the sensor with a timer interrupt and stores readings, with time stamps, in a linked list. For up to seven days it shows the lowest, highest and average temperature.
- **Alarm.** Turns on a LED when the temperature is outside the limits. The user can change the limits (20–25 °C from the start) with the keypad.
- **Light.** Compares two light sensors and turns a servo motor towards the light. A LED is used as the plant light.
- **Day and night.** Aims for 16 hours of light and 8 hours of darkness per day, and shows the hours of sunlight, LED light and darkness.
- **Clock and calendar.** Date and time can be set with the keypad.
- **Fast mode.** Speeds up the clock so that a day can be tested in a short time.
- **Menu.** All functions are reached from a text menu on the display.

## Hardware

| Part | Used for |
|---|---|
| Arduino Due | microcontroller, programmed through its registers |
| Temperature sensor | timer input (TC0) |
| Two light sensors | analog input (ADC) |
| Servo motor | PWM |
| Keypad and display | menu and settings |
| Two LEDs | alarm and plant light |

## Files

| File | Content |
|---|---|
| `main.c` | start-up and main loop |
| `temp.c` | temperature, records and alarm |
| `ADC.c` | light sensors and light hours |
| `PWM.c` | servo motor |
| `timeDate.c` | clock, calendar and fast mode |
| `linkedList.c` | list of temperature records |
| `keypad.c`, `display.c`, `mainMenu.c` | user interface |

The code is in [`DT4012_Gr1`](DT4012_Gr1). The `at91sam3x8.h`, `core_*.h`, `startup_*` and `system_*` files come from the chip supplier.

## Build and run

Open `project.eww` in IAR Embedded Workbench for ARM, build, and download to an Arduino Due with a J-Link debugger.
