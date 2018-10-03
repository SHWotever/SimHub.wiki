## Prerequisites

Simhub only offers one ws2812b output on the arduino. Leds can come in various form factors and can be cascaded (single leds, 8x strand, circle ...) 

![](https://i.imgur.com/ihIiqoI.png)
## Wiring

```
WS8212B -> Arduino
GND -> GND
DIN -> D6
4-7VDC -> 5V
```
 
LEDS have a direction ! **Do not mix up DI/DIN with DO/DOUT !**  DO/DOUT can be used to cascade another strand/leds, and can't be used as an intput. 

![](https://i.imgur.com/KQrDlPx.png)

## Arduino Setup 

See : https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino--Setup

You must configure how many leds are plugged (not how many strands !)
![](https://i.imgur.com/YZuwmJZ.png)

