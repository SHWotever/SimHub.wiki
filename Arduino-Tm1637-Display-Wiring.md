# Introduction

Make sure to buy a 4digit 7 segment **with decimal points** like this one (**keep away from "clock version"**) : 

![](https://i.imgur.com/N2PCrxE.png)

https://www.aliexpress.com/i/32648785549.html

Simhub supports up to 6 TM1637 4 digits 7segments module.

# Wiring

![](https://i.imgur.com/D4GZ7PY.png)
* `VCC` goes to arduino `+5v`
* `GND` goes to arduino `GND`
* `DIO` goes to arduino `D4`
* `CLK` goes to arduino `D3`

To add additionnal modules simply select free pins in the arduino setup tool

Note : On some TM1637 models `clk` **or** `dio` pin (never both at the same time) can be shared across multiple modules. If you configure it with shared pins the setup tool will indicate that there is a pin conflict trying to keep you on a fail-safe configuration, but will allow you to upload anyway and give a try.