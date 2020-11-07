# Introduction

Simhub allows you to use 8x8 RGB Matrix to show gears, flags, spotter or create your own custom animations :

## Sunfounder (DM163) shield wiring (Aka iFlag)

- Using an arduino UNO or even better an arduino leonardo , plug the shield to the arduino :

![](https://i.imgur.com/JoBpNYD.png)

- In sketch setup enable DM163 Matrix

![](https://i.imgur.com/M0Cubud.png)

## WS2812B Matrix 

Wire the matrix to your arduino :

- DIN -> Arduino D6 
- GND -> Arduino GND
- VCC -> Arduino VIN (this will bypass arduino regulator and give more power to the matrix)

![](https://i.imgur.com/L8EnZPt.png)

- In sketch setup enable WS2812B Matrix

![](https://i.imgur.com/aaNwemc.png)
