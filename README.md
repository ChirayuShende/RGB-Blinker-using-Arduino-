# RGB Blinker using Arduino

RGB LED blinking sequence with fast, medium, and slow color phases.

## Overview

This project demonstrates how to control an RGB LED using an Arduino by cycling through multiple colors at different blinking speeds. The LED displays three colors in sequence and repeats the pattern across three timing phases.

The blinking sequence includes:
- Fast phase
- Medium phase
- Slow phase

This project is useful for beginners learning how to control LEDs and create simple lighting patterns using Arduino.

## Hardware Requirements

- Arduino board (Uno, Nano, or compatible)
- RGB LED
- 3 resistors (220Ω recommended)
- Breadboard
- Jumper wires

## Pin Configuration

| RGB LED Pin | Arduino Pin |
|--------------|-------------|
| Red          | 9           |
| Green        | 10          |
| Blue         | 11          |

## Color Configuration

The program uses three predefined colors.

| Color Set | Red | Green | Blue | Result |
|-----------|-----|-------|------|--------|
| Color X | 0 | 255 | 0 | Green |
| Color Y | 0 | 0 | 255 | Blue |
| Color Z | 255 | 0 | 0 | Red |

Values range from **0–255**, which control the intensity of each color channel.

## Blinking Phases

The program cycles through three blinking speeds.

| Phase | Delay Time | Description |
|------|-------------|-------------|
| Phase 1 | 100 ms | Fast blinking |
| Phase 2 | 500 ms | Medium blinking |
| Phase 3 | 1000 ms | Slow blinking |

Each phase shows the three colors in sequence with an OFF period between them.

## How It Works

1. The `setup()` function sets the LED pins as output.
2. The `loop()` function runs continuously.
3. Each color is turned on for a specific amount of time.
4. The LED turns off before switching to the next color.
5. After completing the fast phase, the program repeats the sequence with longer delays for medium and slow phases.

## Upload Instructions

1. Open the Arduino IDE.
2. Connect your Arduino board to your computer.
3. Copy the code into a new sketch.
4. Select the correct board and port.
5. Click **Upload** to send the program to the board.

## Customization

You can change the colors by modifying the RGB values in the code.

Example:

```cpp
int redValuex = 0;
int greenValuex = 255;
int blueValuex = 0;
```

You can also change the blinking speed by adjusting the delay values.

```cpp
delay(100);   // fast
delay(500);   // medium
delay(1000);  // slow
```

## Learning Outcomes

By building this project, you will learn:

- Basic LED control using Arduino
- How to create repeating lighting sequences
- How timing affects LED blinking patterns
- How RGB LEDs combine colors
