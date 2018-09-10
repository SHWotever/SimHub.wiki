# Introduction

Despite the out of box supported components you may want to implement your own hardware and/or logic, it's now possible to add custom message which will be received by the arduino

This feature will be available from 5.4.1 version

# Warning

Please understand that mods made using custom protocol are under your own responsibility and I can't give support for each specific cases.  

# Basics 

## Computer side

The message is built around ncalc, you can specify a message formula, the arduino will receive it in text format, the message is sent when the value changes and when it's not empty (the empty messages are not sent).

**The custom protocol is only available in multiple usb mode. It's a measure to ensure the message is sent to the correct arduino. (Multiple usb can be used even on a single arduino)**

![](https://i.imgur.com/cfv3KZH.png)

## Arduino side

On the arduino side, the custom message handler can be found at the end of the sketch

![](https://i.imgur.com/vE0SDFl.png)

**Don't forget to save your resulting sketch before any update or install of Simhub, the sketch would be overwritten with the latest SimHub version**

## Message format

* The message is sent as a string and ends with a new line (\n, added by simhub automatically). it can contains anything except '\n'
* Empty messages are never sent
* The message is sent only when it changes

# Custom message example

## Building the message :

> Let's say we want to retrieve speed and current gear on arduino.

We build a message splited by semicolons (ex : `100;4`) :

Formula used : 
```ini
format([DataCorePlugin.GameData.NewData.SpeedKmh],'0') + ';' + isnull([DataCorePlugin.GameData.NewData.Gear],'N')
```
> for simplicity in this example we use "format" to remove the decimal part of the speed. 

> We use Isnull to ensure a default value of the gear

![](https://i.imgur.com/7PBR8Oi.png)


## Reading on the arduino 
```c++
if (opt == 'P') {
        // Reads until the semicolon and converts it to integer
	int speed = FlowSerialReadStringUntil(';').toInt();
        // Read until the ends of the message
	String gear = FlowSerialReadStringUntil('\n');
        
        // Sends back the values to simhub, it will show into the log file/panel
	FlowSerialDebugPrintLn("Speed : " + String(speed));
	FlowSerialDebugPrintLn("Gear : " + gear);

}
```

