# Supported displays

 0.96" 4pins I2C oled display

![](https://i.imgur.com/rZsORkP.png)

# Restrictions

Only one OLED display is supported. On multiple usb mode, they will be replicated across all devices and will show the same data.

Oled frame buffer uses lot of arduino memory, it may not be possible to enable it on the smallest arduinos alongside any other features :

- Nano/UNO: **not recommended**, it's OK as the only feature enabled on the arduino
- Micro : **Not enough memory**
- Mega : OK

# Wiring

**Warning, the wiring must be changed depending on the arduino model**
- Uno, Ethernet, Nano : A4 (SDA), A5 (SCL)
- Mega2560 : 20 (SDA), 21 (SCL)
- Leonardo : 2 (SDA), 3 (SCL)
- Due : 20 (SDA), 21 (SCL), SDA1, SCL1

![](https://cdn.pbrd.co/images/1lG0nAX5Z.png)



# Edit the display template

The templates are located into `OLEDTemplate` folder inside simhub install directory
