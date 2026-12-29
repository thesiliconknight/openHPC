# openHPC

Low-voltage carrier board for driving a 220V 300W aluminum PTC hotplate through an external SSR-40DA. All mains AC stays off the board. Built around an LCKFB-GD32VW553-HMQ6 dev board on 2.54mm female headers and powered over its USB-C port.

| Top | Bottom |
| :---: | :---: |
| ![Top View](Images/topbrd.png) | ![Bottom View](Images/btmbrd.png) |

## Hardware

- LCKFB-GD32VW553-HMQ6 (160 MHz RISC-V, 4 MB Flash, 320 KB SRAM, Wi-Fi 6, BLE 5.2)
- LCKFB 2.0" ST7789V2 screen (`C53184555`, 240x320 IPS, FT6336 touch, AP3216C light sensor, 3 buttons) over 18-pin 0.5mm FPC
- External SSR-40DA output on a 5.08mm screw terminal, switched low-side via AO3400A
- Dual 100k NTC 3950 inputs on 2-pin JST-XH (4.7k pull-up for plate, 100k pull-up for ambient)
- 5V PWM cooling fan header (2-pin JST-XH) with AO3400A and SS14 flyback diode
- 3V passive SMD buzzer (`CL5020A-CLDZ`) with AO3400A and SS14 flyback diode
- 5x WS2812B 5050 RGB LEDs with SN74AHCT1G125 level shifter
- 0805 passives and 4x M3 mounting holes

## Pinout

| Pin | Function | Ref |
| :--- | :--- | :--- |
| `PA01` | KEY1 | J1 (3) |
| `PA02` | KEY2 | J1 (2) |
| `PA03` | KEY3 | J1 (1) |
| `PA04` | SSR control | Q1, J5 |
| `PA05` | Ambient NTC | J3 |
| `PA06` | Plate NTC | J2 |
| `PA07` | Fan PWM | Q2, J4 |
| `PA09` | LCD_SDA (MOSI) | J1 (12) |
| `PA10` | LCD_BLK_PWM | J1 (17) |
| `PA11` | LCD_SCLK | J1 (14) |
| `PA12` | LCD_CS | J1 (9) |
| `PA15` | Buzzer PWM | Q3, U2 |
| `PB00` | RGB data | U3, D1-D5 |
| `PB02` | TP_RST | J1 (6) |
| `PB03` | LCD_RST | J1 (7) |
| `PB04` | LCD_DC | J1 (8) |
| `PB11` | TP_INT | J1 (18) |
| `PB12` | I2C_SCL | J1 (4) |
| `PB13` | I2C_SDA | J1 (5) |

Unused / reserved: `PA08`, `PB15` (onboard USB-UART), `PA00`, `PC13`, `BOOT0`, `PB01`, `RESET`.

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
