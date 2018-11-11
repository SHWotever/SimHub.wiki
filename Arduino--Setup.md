# Recommended Arduinos

- Arduino UNO
- Arduino NANO v3 (ATmega328)
- Arduino MEGA
- Arduino Pro MICRO **5V/16Mhz** (Some features such as Tachometer are not supported due to library incompatibility)

# Powering considerations

Lots of setups should work stock with the arduino usb powering, but you may need to add an additionnal 5V power supply if you go above the 500mA power consumption limit
- Connect the ground to the arduino ground and components
- Connect the 5V of your power supply to all the components. **Don't connect the 5v to the arduino 5V.**


# Sketch configuration
Open arduino setup tool, when it asks for Arduino IDE download, Press OK. A window will open to download the required arduino componenents

- Open arduino setup tool

![](https://i.imgur.com/wK0ntcq.png)

-  When it asks for Arduino IDE download, press OK

![](https://i.snag.gy/OqXhTE.jpg)

- The tool is now ready!

![](https://i.snag.gy/KB7wan.jpg)

- Give a unique name to your arduino (it is required to give SimHub ability to support multiple arduinos)

![](https://i.snag.gy/EK2vYW.jpg)

- Enable all the features you want. For instance if you want to enable two TM1638 modules set `2` in the tm1638 enabled module

**All the used pins must be unique, the setup defaults can reuse some pins between features (there are not enough pins to fit all the combinations), please change the pins to ensure that the used pins are unique**

- Select your arduino comport and board and click "upload to arduino"

![](https://i.snag.gy/hVMWfY.jpg)

- Optional but recommended : Save current setup with `Profile\Save profile` menu for later modifications
- You can now close the setup tool.


