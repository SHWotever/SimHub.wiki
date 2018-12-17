![](http://img.dxcdn.com/productimages/sku_138611_1_small.jpg)

### **Warning, this LCD comes with various chip even from DX, please take into consideration that SimHub may not support it**

Screens may come with different I2C addresses, trying these addresses should help : `0x27` or `0x3f` 

If your display still does not work : 
- **Use testing mode** in order to show "hello world" on the screen at arduino startup :
![](https://i.imgur.com/4LrC6tt.png)
- **Verify contrast** (it could be too low preventing you to see text), you can adjust contrast using the blue potentiometer on the I2C backpack.
- **Check the I2C address** using I2C Scanner https://playground.arduino.cc/Main/I2cScanner, if the 22C scanner can't find the LCD check your wiring. 
- **Try using the alternative I2C LCD library** available in the setup tool.

   ![](https://i.imgur.com/0w5C6x7.png)





# Wiring
![](https://i.snag.gy/rnJHX3.jpg)

- Uno, Ethernet, Nano : A4 (SDA), A5 (SCL)
- Mega2560 : 20 (SDA), 21 (SCL)
- Leonardo : 2 (SDA), 3 (SCL)
- Due : 20 (SDA), 21 (SCL), SDA1, SCL1


# What if your screen model is not supported after all tests

If your screen model is not supported by one of the embedded libraries into SimHub you can submit your screen library with a working sample code, exact chip model of the I2C backpack and product link for reference as a feature request in https://github.com/zegreatclan/SimHub/issues/new. 

### How to find a working library ?

Trial and error, search google, ask the product seller .... It can be a very long quest.
