# Tamagotchi
Bare-metal embedded project with ARM Cortex-M4 and an OLED display

![App Demo](assets/tamagotchiGIF.gif)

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

Development Environment:
- [CCS with TI ARM compiler](https://www.ti.com/tool/download/CCSTUDIO)

## How to Use

Power the board and watch the OLED and RGB LED.

### Events
| Bar decrease | Indicator | LED effect     |
|--------------|-----------|----------------|
| Health       | 1         | Flashing blue  |
| Full         | 2         | Flashing yellow|
| Clean        | 3         | Flashing purple|
| Happy        | 4         | Flashing green |

### States
**LED**

| State   | LED color     |
|---------|---------------|
| Healthy | Solid blue    |
| Full    | Solid yellow  |
| Clean   | Solid purple  |
| Happy   | Solid green   |
| Dead    | Solid red     |

**OLED**

| Mood | Image |
|------|-------|
| Happy | <img src="assets/pixil-frame-1-happy.png" alt="happy" width="100"> |
| Ok    | <img src="assets/pixil-frame-2-ok.png" alt="ok" width="100"> |
| Sad   | <img src="assets/pixil-frame-3-sad.png" alt="sad" width="100"> |
| Dead  | <img src="assets/pixil-frame-4-dead.png" alt="dead" width="100"> |

### Actions
| Button | Effect     | Image |
|--------|------------|-------|
| Sleep  | Health up  | <img src="assets/pixil-frame-5-sleep.png" alt="sleep" width="100"> |
| Feed   | Full up    | <img src="assets/pixil-frame-6-feed.png" alt="feed" width="100"> |
| Bathe  | Clean up   | <img src="assets/pixil-frame-7-bathe.png" alt="bathe" width="100"> |
| Play   | Happy up   | <img src="assets/pixil-frame-8-play.png" alt="play" width="100"> |

### Gameplay
- At start, bars for health (H), food (F), clean (C), and joy (J) are full.
- Bar divisions decrease over time.
- Press buttons to raise the corresponding bar
- When a bar hits 0 the pet dies (solid red)
- Press any button to reset
- Days track the highest score
- One day in the game is 10 seconds

## License
MIT
