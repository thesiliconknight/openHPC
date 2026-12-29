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

![Schematic](Images/schems.png)

| Placement | Top Routing | Bottom Routing |
| :---: | :---: | :---: |
| ![Placement](Images/placment.png) | ![Top Routing](Images/tprout.png) | ![Bottom Routing](Images/btrout.png) |

## BOM

| Qty | Part | Package / Note | Ref | Link |
| :---: | :--- | :--- | :--- | :--- |
| 1 | LCKFB-GD32VW553-HMQ6 | On female headers | U1 | [LCSC](https://www.lcsc.com/product-detail/C49304632.html?s_z=h_q_JLCLAB&spm=wm.fly.bg.4.xh___wm.ppx.1.0-0.a&lcsc_vid=FQIIBgdQElVXXgBSQFRaBV1WR1QNAlwAEgNbVgYDTlcxVlNfT1RcVlJWR1NZXzsOAxUeFF5JWBYZEEoKFBINSQcJGk4%3D) |
| 1 | 5020A passive buzzer | 5x2mm SMD, 3V | U2 | [LCSC](https://www.lcsc.com/product-detail/C7544810.html?s_z=n_q_l_5020A&spm=wm.fly.bg.0.stp___wm.ssy.ml.0-0.ent&lcsc_vid=FQIIBgdQElVXXgBSQFRaBV1WR1QNAlwAEgNbVgYDTlcxVlNfT1RcVFRUTlJbUDsOAxUeFF5JWBYZEEoKFBINSQcJGk4dAgUUFAk%3D) |
| 1 | SN74AHCT1G125 | SOT-23-5 | U3 | [LionCircuits](https://www.lioncircuits.com/parts/74AHCT1G125GW-Q10H?srsltid=AY6E963lOqq5ZIlGyoTLX41wX4-yvAdewdJbDSA30jucjGozUimjs25phb8) |
| 3 | AO3400A | SOT-23 | Q1-Q3 | [Ktron](https://www.ktron.in/product/ao3400a-n-channel-mosfet/?srsltid=AY6E961yhvsOPHvSRpaT6T5_l6YhMvyHFXjWED50Uu3HLm8ndhE06KXa4OQ) |
| 5 | WS2812B | 5050 | D1-D5 | [Ktron](https://www.ktron.in/product/ws2812b-rgb-smd-5050-led/?srsltid=AY6E961aE-pju3A2owTVIDuJEvh6tEGU5jmq11XPUY3BiQJGGP_sxrRDqt8) |
| 2 | SS14 | SMA | D6, D7 | [Ktron](https://www.ktron.in/product/ss14-diode/?srsltid=AY6E963Lha1tD2CDsfpgViUC5Z4FjYcNjfKdF10cNo85iB4UmZgZNFFADGo) |
| 1 | 18P 0.5mm FPC connector | SMD | J1 | [LCSC](https://www.lcsc.com/product-detail/C2856802.html?s_z=n_q_FPC-05F-18PH20) |
| 3 | 2P JST-XH male header | 2.5mm pitch | J2-J4 | [Ktron](https://www.ktron.in/product/2pin-jst-xh-male-connector/?srsltid=AY6E960CLy_frkfDxTyL0VVjq3fGEQGhTCzwyp2Jzq8flcYkIFnukDHl5eE) |
| 1 | 2P 5.08mm screw terminal | TB007-508-02 / WJ500V-5.08-2P (`C8465`) | J5 | [LCSC](https://www.lcsc.com/product-detail/C8465.html?s_z=n_q_C8465&globalKeyword=C8465) |
| 1 | 10uF capacitor | 0805 | C1 | [Ktron](https://www.ktron.in/product/10uf-50v-multi-layered-ceramic-capacitor-mlcc-x5r-smd-0805-yageo-cc0805kkx5r9bb106/?srAtid=AY6E960XRh-uFiDV3bYPzrSLmPK7txnmx3grKN5rHwsiNbLmNfnT4r0uPH0) |
| 8 | 100nF capacitor | 0805 | C2-C9 | [Ktron](https://www.ktron.in/product/100nf-50v-ceramic-capacitor-smd-0805/?srsltid=AY6E962VrsPXCl0YYbkej9skU-DeBYLTHD0uRCvRprjfdO2cWzKjYU0-5MQ) |
| 3 | 100 ohm resistor | 0805 | R1, R3, R5 | [Ktron](https://www.ktron.in/product/resistor-100-ohms-1-1-8w-smd-0805/?srsltid=AY6E960GP7y2oNRvuNWXrFGOK55zWhDZ9PkZEKqH5jeEGgGlQ7LNAcmwDs0) |
| 3 | 10k resistor | 0805 | R2, R4, R6 | [Ktron](https://www.ktron.in/product/resistor-10k-ohms-1-1-8w-smd-0805/?srsltid=AY6E9635FKg0k6lDIMDJIxo8wLjPI5SJqJuIqnHJalcbuf9b-EiXaKv1298) |
| 1 | 330 ohm resistor | 0805 | R7 | [Ktron](https://www.ktron.in/product/resistor-330-ohms-1-1-8w-smd-0805/?srsltid=AY6E961WhSg4COn51YKKhS3TpZkeI1FYn_JdcLgJvCw8EBItuhB3TCWZuVY) |
| 3 | 4.7k resistor | 0805 (1% for R10) | R8-R10 | [Ktron](https://www.ktron.in/product/resistor-4-7k-ohms-5-1-8w-smd-0805/?srsltid=AY6E962xY9k66FSqKaJsR15es-AzgQ4HI_EUjAGPw4uwvq6sb1Y7ld_wY9Q) |
| 1 | 100k resistor | 0805 (1%) | R11 | [Ktron](https://www.ktron.in/product/resistor-100k-ohms-1-1-8w-smd-0805/?srsltid=AY6E961ckWxpnJSXxqbCHqRl60cQLPDKeIo8HB2wl3--12Bu0vbBeL-tb2U) |

Off-board: [LCKFB 2.0" ST7789 screen](https://www.lcsc.com/product-detail/C53184555.html?s_z=h_q_JLCLAB&spm=wm.fly.bg.3.xh___wm.ppx.1.0-0.a&lcsc_vid=FQIIBgdQElVXXgBSQFRaBV1WR1QNAlwAEgNbVgYDTlcxVlNfT1RcVlJWR1NZXzsOAxUeFF5JWBYZEEoKFBINSQcJGk4%3D), [18P 0.5mm FPC cable](https://www.sunrom.com/p/18-way-05mm-pitch-15cm-length-ffc-cable-same-direction), [SSR-40DA](https://robu.in/product/dc-ac-ssr-40da-solid-state-relay-module-3-32vdc24-380vac-40a/), [220V 300W PTC aluminum plate](https://easyspares.in/all-category/tools--instruments/soldering-equipment/other-soldering-equipment/aluminum-ptc-heating-plate-led-remover-multiperpose-hot-plate-ac-220v-300w?srsltid=AY6E962A0AW0iM8yfp858j_pmdt1S0ZZbJcJpVzmP0sd9SvjRXoCmQzk), [2x 100k NTC 3950 thermistors](https://robu.in/product/high-temperature-ntc-100k-thermistor-with-1-meter-cable/?gad_source=1&gad_campaignid=17427803012&gclid=Cj0KCQiArsjZBhCbARIsAIeuNokVPdVuUQ0hnOo1yYZ_HXC-gFgIuh_bV3bBz2Vx6E0RowAIu8Ph3eoaAvgdEALw_wcB), [5V cooling fan](https://robu.in/product/dc-5v-4020-hydraulic-centrifugal-fan-with-xh2-54-2p-30cm-cable-size404020mm/?gad_source=1&gad_campaignid=20381096599&gclid=Cj0KCQiArsjZBhCbARIsAIeuNon7rfz_2tuxJ1uBlQevVgJRXOx2vnyCVzcvIwHuK2-43SVOUyyipzgaAscCEALw_wcB).

## License

Licensed under CERN-OHL-S-2.0. See `LICENSE` for the full text.
