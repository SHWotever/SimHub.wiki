![](http://img.dxcdn.com/productimages/sku_138611_1_small.jpg)

Warning, this LCD comes with various chip even from DX, please take into consideration that SimHub may not support it out of box, see FAQ for additional troubleshooting

If display does not works
Try replacing the I2C lcd library (delete the old LiquidCrystal_I2C folder from arduino) and try this one :

https://github.com/marcoschwartz/LiquidCrystal_I2C or this one https://codeload.github.com/marcoschwartz/LiquidCrystal_I2C/zip/master 

Also trying these addresses should help : `0x27` or `0x3f` 

# Wiring
![](https://i.snag.gy/rnJHX3.jpg)