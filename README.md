# openHPC

Low-voltage carrier board for driving a 220V 300W aluminum PTC hotplate through an external SSR-40DA.

| Top | Bottom |
| :---: | :---: |
| ![Top View](Images/topbrd.png) | ![Bottom View](Images/btmbrd.png) |

## Why

Built this because I wanted something close in quality to an expensive hotplate while keeping the whole build under $30, and as a successor to my previous hotplate controller (Ignis). I also didn't want to need a specific GaN charger just to power it, so the plate runs straight off wall voltage through the SSR and the board just takes a normal 5V phone charger.

## Parts Used

- LCKFB-GD32VW553-HMQ6
- LCKFB 2.0" ST7789V2 screen over 18-pin 0.5mm FPC
- FOTEK SSR-40DA switched via AO3400A on the PCB
- Dual 100k NTC 3950 inputs via 2-pin JST-XH (4.7k pull-up for plate, 100k pull-up for ambient)
- 5V cooling fan header (2-pin JST-XH) via AO3400A.
- 3V passive SMD buzzer (5020A) through a AO3400A and SS14 flyback diode
- 5x WS2812B 5050 RGB LEDs with SN74AHCT1G125 level shifter for erm.. "STATUS" purposes
- 0805 passives and 4x M3 mounting holes

## Schematic and Layout

![Schematic](Images/schematics.png)

| Top Routing | Bottom Routing |
| :---: | :---: |
| ![Top Routing](Images/routing_topbrd.png) | ![Bottom Routing](Images/routing_btmbrd.png) |

## BOM

| Qty | Part | Package / Note | Ref |
| :---: | :--- | :--- | :--- |
| 1 | LCKFB-GD32VW553-HMQ6 | On 2x 1x20 2.54mm female headers | U1 |
| 1 | CL5020A-CLDZ passive buzzer | 5x2mm SMD, 3V, 12 ohm | U2 |
| 1 | SN74AHCT1G125 | SOT-23-5 | U3 |
| 3 | AO3400A | SOT-23 | Q1-Q3 |
| 5 | WS2812B | 5050 | D1-D5 |
| 2 | SS14 | SMA | D6, D7 |
| 1 | 18P 0.5mm FPC connector | SMD | J1 |
| 3 | 2P JST-XH male header | 2.5mm pitch | J2-J4 |
| 1 | 2P 5.08mm screw terminal | TB007-508-02 / WJ500V-5.08-2P (`C8465`) | J5 |
| 1 | 10uF capacitor | 0805 | C1 |
| 8 | 100nF capacitor | 0805 | C2-C9 |
| 3 | 100 ohm resistor | 0805 | R1, R3, R5 |
| 3 | 10k resistor | 0805 | R2, R4, R6 |
| 1 | 330 ohm resistor | 0805 | R7 |
| 3 | 4.7k resistor | 0805 (1% for R10) | R8-R10 |
| 1 | 100k resistor | 0805 (1%) | R11 |

Off-board: LCKFB 2.0" ST7789 screen (`C53184555`), 18P 0.5mm FPC cable, SSR-40DA, 220V 300W PTC aluminum plate, 2x 100k NTC 3950 thermistors, 5V cooling fan.

## License

Licensed under CERN-OHL-S-2.0. See `LICENSE` for the full text.
