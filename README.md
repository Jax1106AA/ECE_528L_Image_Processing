# ECE 528/L - Lab 6: Image Processing

**California State University, Northridge**  
**Department of Electrical and Computer Engineering**

**Authors:** Aolany Acosta and Hernan Zapien Robles

## Overview

This project uses the MSP432P401R microcontroller to control an Adafruit 1.8-inch ST7735R color TFT LCD through SPI communication. Images are stored in flash memory as 16-bit BGR565 pixel arrays and displayed on the LCD.

The project also applies Sobel edge detection to the selected image. The MSP432 LaunchPad push buttons control image selection and switch between the original image, edge-detected image, and a personalized name-and-color screen.

## Required Hardware

- TI MSP432P401R LaunchPad
- Adafruit 1.8-inch ST7735R color TFT LCD
- Breadboard
- Jumper wires
- USB-A to Micro-USB cable

## LCD Pin Connections

| LCD Signal | MSP432 Connection | Purpose |
|---|---|---|
| LITE | 3.3 V | LCD backlight |
| MISO | Not connected | Not used |
| SCK | P9.5 | SPI clock |
| MOSI | P9.7 | SPI data from MSP432 |
| TFT_CS | P9.4 | LCD chip select |
| CARD_CS | Not connected | microSD card not used |
| D/C | P9.6 | Data/command selection |
| RESET | P9.3 | LCD hardware reset |
| VCC | 3.3 V | LCD power |
| GND | GND | Ground |

## SPI Configuration

The EUSCI_A3 peripheral is configured with the following settings:

- SPI Mode 0
- Master mode
- 4 MHz serial clock
- Most-significant bit first
- 8-bit data transfers
- Manually controlled active-low chip select

## Included LCD Tests

The program performs three startup tests:

1. Character test using different text sizes and colors
2. Graphics test displaying cubic and linear functions
3. Shapes test displaying color bars, lines, circles, and rectangles

Each test is displayed for approximately three seconds.

## Task 6.1: Cycling Through Multiple Images

Two original images are stored in flash memory:

- Cat
- Pikachu

Pressing **S1 (P1.1)** cycles through the original images:

```text
Cat → Pikachu → Cat → ...

Only one edge-detected image is stored in SRAM at a time. When edge detection is requested, the Sobel algorithm processes the currently selected original image and writes the result into the shared edge_image array.

The button logic detects only the initial button press, preventing a held button from cycling continuously.
Task 6.2: Name and Favorite Color
Pressing S2 (P1.4) alternates between:
1. The Sobel edge-detected version of the currently selected image
2. A personalized screen displaying:
   - Aolany
   - Acosta
   - Blue-gray favorite color
The blue-gray color is generated using:
ST7735_Color565(70, 100, 130)

When S1 is pressed, the next original image is selected and the S2 sequence resets. The next S2 press will display the edge-detected version of the newly selected image.
Button Behavior
Button	Action	LCD Label	LED1
S1	Select next original image	Current: Original	Off
S2, first press	Display current image edges	Current: Edges	On
S2, second press	Display name and blue-gray color	None	On
Additional S2 presses	Alternate between edges and name/color	Varies	On
Software Files
File	Purpose
main.c	LCD tests, button processing, and screen-selection logic
src/ST7735.c	ST7735R display driver
src/EUSCI_A3_SPI.c	SPI communication driver
src/Edge_Detection.c	Grayscale conversion and Sobel edge detection
src/cat.c	Cat image stored as a BGR565 array
src/pikachu.c	Pikachu image stored as a BGR565 array
tools/image_to_st7735.py	Converts source images into C pixel arrays
Source Images
The img folder contains the original image files:
- cat.jpg
- pikachu.png
These images were converted into BGR565 arrays using tools/image_to_st7735.py.
Current Verification Status
The completed software builds successfully in Code Composer Studio.

Hardware verification is pending until the MSP432 LaunchPad and ST7735R LCD are available. The LCD wiring, image output, push-button behavior, and Sobel edge-detection output must be tested before the final in-person demonstration.
Author Contributions
Aolany Acosta and Hernan Zapien Robles worked together on the implementation and documentation. The completed project includes multiple-image selection, Sobel edge detection, button edge detection, and the personalized name-and-color display.