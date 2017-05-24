## # Recommended Arduinos

- Arduino UNO
- Arduino NANO v3 (ATmega328)
- Arduino MEGA

# Powering considerations

Lot of setups should work stock with the arduino usb powering but you may need to add an additionnal 5V power supply if you goes above the 500mA power consumption
- Connect the ground to the arduino ground and components
- Connect the 5V of your power supply to all the components. **Don't connect the 5v to the arduino 5V.**

# Arduino IDE preparation

- Download arduino IDE : https://www.arduino.cc/download_handler.php?f=/arduino-1.6.3-windows.zip (1.6.3 recommanded) 
- Unzip arduno IDE
- Go into `C:\Program Files (x86)\SimHub\_Addons\Arduino`
- Copy the content of the libraries folder `C:\Program Files (x86)\SimHub\_Addons\Arduino\Libraries` into your arduino libraries folder

# Sketch configuration
- Go into `C:\Program Files (x86)\SimHub\_Addons\Arduino\DisplayClientV2\SetupAssistant`
- Open TemplateFiller.exe

![](https://i.snag.gy/E56If1.jpg)

- Give a unique name to your arduino (it is required to give SimHub ability to support multiple arduinos)

![](https://i.snag.gy/jhKkEI.jpg)

- Enable all the features you want. For instance if you want to enable two TM1638 modules set `2` in the tm1638 enabled module

**All the used pins must be unique, the setup defaults can reuse some pins between features (there are not enough pins to fit all the combinations), please change be pins to ensure that the used pins are unique**

- Save the configured sketch by pressing on `Save sketch`
- Optional but recommended : Save current setup by clicking on `Save profile` for later modifications
- Open your arduino IDE previously configured and open the sketch : `C:\Program Files (x86)\SimHub\_Addons\Arduino\DisplayClientV2\DisplayClientV2.ino`


