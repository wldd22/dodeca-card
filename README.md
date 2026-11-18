# Dodeca Card

A stylised business card with segmented displays and a capacitive slider.

![PCB](images/pcb_front.png)

## Details
PCB made in **KiCad**<br>
Firmware uses **CircuitPython**

**Components**:
- **Seeed Studio XIAO ESP32S3**: Microcontroller
- **MAX7219-HLF-5V**: Display Driver IC
- **0.56 inch 4 Digit 7 Segment Display**: Segmented displays
- **MCMF006FF3002A50**: Through Hole Resistor

**Features**:
- **8 seven-segment digits**, in two sets, connected via a MAX7219 driver
- 8 step **capacitive touch** slider

## About
This project, inspired by [Mitxela's StyloCard](https://mitxela.com/projects/stylocard),
was originally made for week 4 (Display week) of Hack Club's Half Life. I wanted to make
a compact board with stylised graphics on it and a simple display that could show live
values or text updating, like a countdown, an RSS feed, or Github stars.

The touch slider at the bottom of the board acts as a multi-purpose input. It can be used
to scroll through text, select/change options, or adjust values smoothly. It has 8 steps,
corresponding to the 8 digits on the display, meaning it can also be used to individually
target digits on the display.

## Images

### Schematic

![Schematic](images/schematic.png)

### PCB Routing

![Routing](images/routing.png)

## BOM

Item  | Description  | Quantity  | Source  | Cost  | Amount
--- | --- | --- | --- | --- | ---
PCB  |  The board  |  1  |  [JLCPCB](https://jlcpcb.com/)  |  $6.90  |  $6.90
MCMF006FF3002A50 30kΩ Through Hole Resistor  |  Rset resistor for the MAX7219  |  11  |  [Robu](https://robu.in/product/mcmf006ff3002a50-multicomp-pro-through-hole-resistor-30-kohm-mcmf-series-600-mw-%C2%B1-1-axial-leaded-250-v/)  |  $0.01  |  $0.11
MAX7219-HLF-5V  |  8 Digit Display Driver IC  |  1  |  [Robu](https://robu.in/product/1-month-warranty-851/)  |  $0.75  |  $0.75
0.56 inch 4 Digit 7 Segment Display (2 pcs.)  |  Segmented Displays  |  1  |  [Robu](https://robu.in/product/0-56-inch-red-4-digit-7-segment-led-display-cc-12pin/)  |  $0.73  |  $0.73
Seeed Studio XIAO ESP32S3  |  The microcontroller  |  1  |  [Robu](https://robu.in/product/seeed-studio-xiao-esp32s3-2-4ghz-wifi-ble-5-0/)  |  $12.03  |  $12.03
Estimated total shipping  |  -  |  1  |  -  |  -  |  $9.86
TOTAL  |  |  |  |  |  $30.38
