# Tamagotchi
Bare-metal embedded project with ARM Cortex-M4 and an OLED display

## Features
- Interactive pet with 4 status bars (health, full, clean, happy)
- Timed events that decrease bars and flash the RGB LED
- Button inputs to increase bars
- SSD1306 OLED display for bars, mood, and days alive
- Death state + reset
- Runs from USB or power bank (no PC required after flashing)

## Hardware
- TI Tiva C Series LaunchPad (TM4C123GH6PM)
- 0.96" SSD1306 OLED (I2C, address 0x3C)
- Common-cathode RGB LED + 3× 330 Ω resistors
- 4× push buttons
- Breadboard + jumper wires

## Wiring
| Signal     | Pin     | Notes                 |
|------------|---------|-----------------------|
| LED Red    | PA2     | 330 Ω resistor        |
| LED Green  | PA3     | 330 Ω resistor        |
| LED Blue   | PA4     | 330 Ω resistor        |
| LED GND    | GND     |                       |
| OLED VCC   | 3.3V    |                       |
| OLED GND   | GND     |                       |
| OLED SCL   | PB2     |                       |
| OLED SDA   | PB3     |                       |
| Buttons    | PD0–PD3 |                       |

<img src="assets/hardwareDiagram/module_connections.png" alt="Module Connections Diagram" width="500">

## Software
- Bare-metal C
- Custom register headers
- SysTick 1 ms tick
- I2C master driver written from the datasheet
- Simple state machine for pet logic

## Building & Flashing
1. Open the project in Code Composer Studio (I used version CCS 21.0.1 for this proejct)
2. Select the TM4C123GH6PM target
3. Build and flash via the on-board ICDI debugger

Requirements:
- [CCS with TI ARM compiler](https://www.ti.com/tool/download/CCSTUDIO)
- EK-TM4C123GXL LaunchPad

## How to Use
- Power the board
- Watch the OLED and RGB LED
- Press buttons to raise the corresponding bar
- When a bar hits 0 the pet dies (solid red)
- Press any button to reset

## Demo
Quick demo of the project [Demo](https://www.youtube.com/watch?v=jmxPe-adV7s).
