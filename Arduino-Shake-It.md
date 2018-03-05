Warning ! ShakeIt plugin is only available in beta state.

https://www.youtube.com/watch?v=0UWmvRivmQg

# Wiring 

##  Adafruit Motor Shield V2 (Or clone)

This is the recommended board

Using an arduino UNO , 7v to 12v power source can be plugged on the arduino power plug
![](https://i.imgur.com/JNRebZj.png)

### Stacking Shields

SimHub supports up to 3 stacked boards : 

See https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino/stacking-shields

SimHub is using the following addresses : 

- Shield 1(0x60); // Default address, no jumpers
- Shield 2(0x61); // Rightmost jumper closed
- Shield 3(0x62)


## DK Motor shield (Or clone), Board not recommanded !!!

The DK Motor shield have power issue with SimHub, this is still under investigations.

Using the shield stacked on arduino UNO 
![](https://i.imgur.com/mI3nq6n.png)

> You can eventually push the power source up to 12v for more power ,at your own responsability

# Arduino setup

- Enable the motor shields using the arduino setup tool 
https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino--Setup

- Enable Shake It plugin in SimHub settings
   - 1 : Go to settings / plugins
   - 2 : Check the ShakeIt plugin
   - 3 : When leaving the settings the plugin will be enabled
![](https://i.imgur.com/9L8k5Vm.png)