---
title: "openHPC"
github: ""
description: "A open-sourced 220V Hotplate controller powered by a LCKFB-GD32VW553-HMQ6 Devboard (Cheap+powerful enough for screen and wifi) with a 2-inch Screen"
created_at: "2026-12-16"
total_time: "8h 24m"
---

# December 16, 2026: Researched What parts to use and made a custom symbol, etc

I first of all researched what parts to use, i first of all thought what mcu to use i had first thought of using the ESP32-S3-N16R8 as im using a Screen and needed WiFi for OTA updates etc, but its wayy expensive (5$) so instead of that i had browsed on lcsc before and i saw the JLCLAB LCKFB-GD32VW553-HMQ6 Devboard, its cheap + has enough ram and compute for the screen, and has WIFI and BLE too for OTA updates and alerting on my phone and other similar features, but neither its symbol or footprint have been created so i have to make those too. Also thought of adding a Piezo buzzer for alerting its reached the set Temps, also adding 5-WS2812B-2020 leds for fun ig? And a 18-pin FPC for the Screen. Added a 2 pin connector for the SSR, 2 more 2 pin connectors for the two thermistors im adding, and another 2 pin connector for the cooling fan. Also i alr have the Heating plate with me its a 220V 300W PTC heating plate, and ive decided to keep 220V off the board as im kinda scared to route 220V on the pcb, for now ima use a separate mobile charger to power ts. I created the symbol of the GD32V Devboard by looking at some tutorials and added the pins according to the pinouts in the datasheet. And reused the RPI pi pico footprint for this as there the same/similar.
![](https://fabricate.hackclub-assets.com/20231bda7c296e1c2729c7e2849586578575c34387ccf9c6d484b443182a8730/image-png/Screenshot_2026-12-16_15-15-45.png)
![](https://fabricate.hackclub-assets.com/de7c450fc9bd90eb5c3df3f3303414255212d108e28d4b1dff158b6ea95310bb/image-png/Screenshot_2026-12-16_15-16-06.png)
![](https://fabricate.hackclub-assets.com/6b090af903fca94579d701a9ee7b48fcb502cdd3f213d86679906128c1dce7ad/image-png/Screenshot_2026-12-16_15-18-48.png)
This is how my schematics are lookin rn:-
![](https://fabricate.hackclub-assets.com/e584f868bdacbc22c7d4852e2dab6f3321f248956c36bacd559c242a9fae865e/image-png/Screenshot_2026-12-16_15-19-20.png)

**Total time spent: 1h 18m**

# December 20, 2026: Completed the schematics and completed the PCB & Silkscreen

I completed the whole schematics and pcb routing, for the schematics i had to modify the symbol a bit as it was messing up the actual footprint in the PCB editor and the for other stuff like the connectors for the 2 ntc's and the fan, i used the JST 2-pin 2.50mm footprints for them, and for the SSR connector i used the 2-pin 5.08mm Terminal Block Connector.
And on the SSR, Fan connectors and the Buzzer i used a A03400A mosfets for switching them on and off as the GPIO's don't have enough power for them so connecting them with the mosfets would be safe and easier thing to do. And for every connection made to the mosfets ive added a 100E and 10k pull-up resistors for protecting the mcu pins from a current spike and so that the mosfets dont accidentally turn on when the mcu resets/boots. And I added SS14 diodes on the fan connector and buzzer to protect the mosfets and pin mcu from Reverse Voltage spikes as both are inductor/coil based components. Ive ofc added decaps for every individual WS2812B and one 10uF bulk capacitor too just to be safe also added a level shifter for the data pin of the rgbs. Also added 4 M3 size screw holes. And for the pcb placement and routing part, i first selected the size i want the pcb to be then put all the compoenets as efficiently as possible, btw i had first decided to use 0603 components but then changed them to 0805 on seeing how empty the board felt. So i had to redo the component placement then i did the pcb routing, i used 0.4mm wide traces for power rails and the normal width for signal pin connections. I placed all the connectors to the right side and the row of RGB leds to the left side, and the Dev-board in the middle, double checked the orientation of the FPC Connector is right. Dass it, i mean honestly there is more but like its not so important stuff like the resistor, capacitor etc placement, so ive left that out. Also added the silkscreen art, it looks soo neat (maybe the most polished pcb ive ever made), i locked in since morning and ive completed it now. Really proud of ts. Next im cleaning the schematics a bit.

![](https://fabricate.hackclub-assets.com/d6b5d0bfc31cee3f5d07dc83d5206f8eca1797fd513f2ee87fdeef41fd597e34/image-png/Screenshot_2026-12-20_20-18-52.png)
![](https://fabricate.hackclub-assets.com/f96d7bfb1284d9996b16457ddd5ad0b2375701d08d01c9233066b6014980b812/image-png/Screenshot_2026-12-20_15-36-16.png)
![](https://fabricate.hackclub-assets.com/40aaf6b46010cf4b8a943c589292ae01ac6b85a16aa12717696a5afad3213e30/image-png/Screenshot_2026-12-20_22-02-31.png)
![](https://fabricate.hackclub-assets.com/f7d29fd3f6a5a7fce33e0d55a8f0ad1778d4d1c1c28a28f23aab15ad1ad60d1c/image-png/Screenshot_2026-12-20_22-02-51.png)

**Total time spent: 6h 48m**

# December 23, 2026: Cleaned the schematics

I completed the schematics of the board by cleaning the schematics, now it looks way better with everything labelled. Didnt spend much time doing this tho, next im making the github repo for ts.
Also btw heres the before and after.
Before:-
![](https://fabricate.hackclub-assets.com/b2609b383c9a97b83466ec4db21b368d9671bb8245c4f26eb3ad85ccce04f133/image-png/Screenshot_2026-12-23_18-55-07.png)
After:-
![](https://fabricate.hackclub-assets.com/0027b5b1f7f0f94e3a5d690f77f1c8154619f11af4c611b1ea7630f9c75c8fb9/image-png/Screenshot_2026-12-23_18-51-16.png)

Thats it for now!

**Total time spent: 18m**

