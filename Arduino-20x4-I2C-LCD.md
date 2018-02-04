![](http://img.dxcdn.com/productimages/sku_138611_1_small.jpg)

### **Warning, this LCD comes with various chip even from DX, please take into consideration that SimHub may not support it out of box**

Screens may come with different I2C addresses, trying these addresses should help : `0x27` or `0x3f` 

If display still does not works, try replacing the I2C lcd library (delete the old LiquidCrystal_I2C folder from arduino) and try these ones for each I2C address :

- https://github.com/marcoschwartz/LiquidCrystal_I2C -
- https://codeload.github.com/marcoschwartz/LiquidCrystal_I2C/zip/master 
- https://bitbucket.org/fmalpartida/new-liquidcrystal/downloads/NewliquidCrystal_1.3.4.zip

**Warning**
* The library must be replaced inside the SimHub arduinoide folder here `C:\Program Files (x86)\SimHub\_Addons\Arduino\ArduinoIDE\arduino-1.6.13\libraries`
* If the downloaded library does not comes with the exact name `LiquidCrystal_I2C` please rename it to this exact name.
* Make sure to delete the old library folder `LiquidCrystal_I2C` before copying the new one

# Wiring
![](https://i.snag.gy/rnJHX3.jpg)

- Uno, Ethernet, Nano : A4 (SDA), A5 (SCL)
- Mega2560 : 20 (SDA), 21 (SCL)
- Leonardo : 2 (SDA), 3 (SCL)
- Due : 20 (SDA), 21 (SCL), SDA1, SCL1

# 1602 Support Hack 
Modify begin :
```c
I2CLCD.begin(16,2);
```
Modify the `Read20x4LCD` method like this :
```c
void Read20x4LCD() {
    while (FlowSerialAvailable() < 2)
    {
    }
 
    int row = FlowSerialRead();
    // Read the full line (20 chars long)
    String text = FlowSerialReadStringUntil('\n');
    // Skip lines above index 2
    if(row < 2){
          I2CLCD.setCursor(0, row);
          // Cut the line to 16 chars and print it
          I2CLCD.print(text.substring(0,15));
    }
}
```