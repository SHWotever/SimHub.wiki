## Prerequisites

Simhub only offers one ws2812b output on the arduino. Leds can come in various form factors and can be cascaded (single leds, 8x strand, circle ...) 

![](https://i.imgur.com/ihIiqoI.png)

## Caution to RGB encoding !

Some ws2812b may have a different RGB encoding and colors may be reversed. Simhub offers a way to configure the encoding at setup, but you can't mix encoding between multiple cascaded strands. 


![](https://i.imgur.com/DjgXfA0.png)

See [#known-strands-which-have-a-different-encoding](#known-strands-which-have-a-different-encoding) for a list of known models having this "difference"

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

See : https://github.com/zegreatclan/SimHub/wiki/Arduino--Setup

You must configure how many leds are plugged (not how many strands !)
![](https://i.imgur.com/YZuwmJZ.png)

## Testing your leds

During the setup you can configure the sketch in "testing" mode (see Arduino setup capture above), it will light up all the leds in red. This won't totally ensure you that your hardware is totally working but it's a first test to do in case of issues. If all leds are not lighting up, check your wiring and eventually change the first led strand showing issues. 

ws2812b Leds works like a "chain", if one led is not working it may not send data to the next one and all the next leds would be dead.

## Some advanced leds usage examples : 
https://github.com/zegreatclan/SimHub/wiki/Arduino---some--RGB-leds-configurations-examples

## Known strands which have a different encoding

![](https://i.imgur.com/01nVO9l.png)


