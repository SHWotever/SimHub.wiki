![](http://img.dxcdn.com/productimages/sku_138611_1_small.jpg)

**Warning, this LCD comes with various chip even from DX, please take into consideration that SimHub may not support it out of box**

Screens may come with different I2C addresses, trying these addresses should help : `0x27` or `0x3f` 

If display still does not works, try replacing the I2C lcd library (delete the old LiquidCrystal_I2C folder from arduino) and try these ones for each I2C address :

- https://github.com/marcoschwartz/LiquidCrystal_I2C -
- https://codeload.github.com/marcoschwartz/LiquidCrystal_I2C/zip/master 
- https://bitbucket.org/fmalpartida/new-liquidcrystal/downloads/NewliquidCrystal_1.3.4.zip



# Wiring
![](https://i.snag.gy/rnJHX3.jpg)

- Uno, Ethernet, Nano : A4 (SDA), A5 (SCL)
- Mega2560 : 20 (SDA), 21 (SCL)
- Leonardo : 2 (SDA), 3 (SCL)
- Due : 20 (SDA), 21 (SCL), SDA1, SCL1