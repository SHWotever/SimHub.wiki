**Warning ! ShakeIt plugin is only available in beta state.**

https://www.youtube.com/watch?v=0UWmvRivmQg

**For legacy ShakeIt users  (standalone version) you have to upload the simhub sketch (see [Arduino Setup](#arduino-setup))**

# Wiring 

##  Adafruit Motor Shield V2 (Or clone)

**This is the recommended board**

**Adafruit motor shield V2 is rated for 1.7A (up to 3Amps peak)**

Using an arduino UNO , 7v to 12v (4Amps recommended) power source can be plugged on the arduino power plug.  
If using the arduino power plug the VIN jumper must be installed on the Motor Shield.
![](https://i.imgur.com/JNRebZj.png)

### Stacking Shields

SimHub supports up to 3 stacked boards : 

See https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino/stacking-shields#addressing-the-shields

SimHub is using the following addresses : 

- Shield 1 : 0x60, Default address, no jumpers
- Shield 2 : 0x61, Rightmost jumper closed
- Shield 3 : 0x62

### About parasites 

#### Diagnostic

In some conditions the motor operation can generate enough parasites to freak out the arduino board. The symptoms when this happens could be one or more of the following :
- Disconnects and reconnects during operation
- Disappearing serial port until unplugging the usb lead plugging it back (which will reset the arduino usb chip)
- Motors operation freeze or stop during the game

#### Solutions

- Make sure your power source is not the bottleneck : some power source does not really deliver what they are rated for and voltage will drop or go crazy when reaching it's limit.
- Avoid USB HUB (yes yes yes !)
- Try swapping usb cable/usb port
- Separate the power supply from the arduino by using the power connector available on the board (and remove the power jumper), see the manufacturer documentation : https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino?view=all#faq-13). 
- Use small capacitors, see the manufacturer documentation : https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino?view=all#faq-17

## Monster Moto Shield

Monster moto shield can be used for higher power requirements like boat blowers. 

**Note There are various boards quality available, and defective boards happens more often as it should. You can test your board using the sparkfun sample code http://cdn.sparkfun.com/datasheets/Dev/Arduino/Shields/MonsterMoto_Shield_Example.pde**

**For high power applications you might need to add a passive cooling (heatsink, or eventually active (heatsink + fan ) to the board chips**

Just plug the shield to the arduino : 

![](https://i.imgur.com/1yt29DU.png)

## PWM Fans

SimHub supports up to two PWM fans (4 pins connector)
**Make sure to pick a fan capable of totally stopping** 
Lot of PWM fans will have a minimum speed but won't totally stop, alternatively you can add a simple switch on the power line.

![](https://i.imgur.com/0iZwcOi.png)
- Plug 12 V to a 12v power source
- GND to arduino and power source ground
- PWM pin to arduino 
    - Arduino Uno : pins 9 or 10
    - Arduino Leonardo pins : 9, 10 or 11
    - Arduino Mega pins : 11, 12 or 13
- Tach pin can be left unplugged

Calibration : Some fans will reach their maximum speed fastly, or not start at low output, you can calibrate the "bounds" at sketch upload by defining "min" and "max" values

## DK Motor shield (Or clone), Board not recommended


The DK Motor shield has limited power, if you can you should take the Adafruit Motor Shield V2


Using the shield stacked on arduino UNO 
![](https://i.imgur.com/mI3nq6n.png)

> You can eventually push the power source up to 12v for more power, at your own responsibility

# Arduino setup

- Enable the motor shields using the arduino setup tool 
https://github.com/zegreatclan/SimHub/wiki/Arduino--Setup

- Enable Shake It plugin in SimHub settings
   - 1 : Go to settings / plugins
   - 2 : Check the ShakeIt plugin
   - 3 : When leaving the settings the plugin will be enabled
![](https://i.imgur.com/9L8k5Vm.png)

- Make sure arduino is enabled :

   ![](https://i.imgur.com/46qQXtn.png)

- Test the motors :

   ![](https://i.imgur.com/vd18BHW.png)

# ShakeIt Configuation 



## Effects configuration 
![](https://i.imgur.com/K2z1uLT.png)
- 1 : Enable live preview : Enable live output graph (10), the graph will show the real time output of the effect 
- 2 : Effect toggle : Enable or disable the effect
- 3 : Feedback factor : it's the general gain of the effect, the higher the value is, the stronger the effect
- 4 : Minimum force : Outputs lower to this value will get raised to the minumum force (% of the output, 0 has no effet)
- 5 : Maximum force : Outputs higher to this value will get lowered to the maximum force (% of the output, 100 has no effet) 
- 6 : Threshold : Output values lower to this value will get cut and won't generate any output to the motors
- 7 : Curve style : The "Gamma" curve is highly suggested, Gamma factor (8) will change the response curve : 
    - Gamma factor = 1 : linear response 
    - Gamma factor > 1 : faster response for smaller effects 
    - Gamma factor < 1 : smaller response for smaller effects 
- 9 : Response curve : Shows the response effect for the effect : 
    - a straight line means a linear output : 
        
        ![](https://i.imgur.com/Yl4px6d.png)

    - a curved line to the top means the smaller effect will be more sensible 

        ![](https://i.imgur.com/rxTe339.png)

    - a curved line to the bottom means the smaller effect will be less sensible 

        ![](https://i.imgur.com/N9JXjWY.png)

## Output mixer configuration

![](https://i.imgur.com/gmBVCGT.png)

- 1 : Number of outputs enabled (Supported boards always comes with 4 outputs per board so you will enable it by 4 steps (4- 8 - 12 ...)
- 2 : General power : Controls all the motors power at a time, 
- 3 : Mixer : For each output you can balance precisely all the available effects

## How to configure effects

Default settings are neutral, you need to configure Simhub to match your hardware needs and your tastes.
To configure it, you can enable "Live output preview" to see the effects in real time. You can also use the record/replay feature to tune it later out of game. (see https://github.com/zegreatclan/SimHub/wiki/NCalc-scripting---Introduction#getting-live-data-while-working)

## Fanatec pedals vibration motor support

Support only works on standalone pedals (not through the wheel base)
You can redirect any output to your pedals, simply check "send to fanatec brake" or "send to fanatec throttle" :
![](https://i.imgur.com/PcKld8V.png)

## Forcefeel pad support

https://eu.realteus.com/products/forcefeel

> Known limitations : currently  separating outputs between arduino and forcefeel seat is not possible. Work is in progress to solve this.

- Make sure ForceFeel control center is closed.
- Enable ForceFeel connectivity :
![](https://i.imgur.com/l33AZbr.png)
- Set ShakeIt to 8 outputs :
![](https://i.imgur.com/iLVbTRS.png)



