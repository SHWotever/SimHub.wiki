**Important : These messages do not indicate that the CH340G chip is fake as it can't be detected automatically. These messages are only intended to catch your attention about potential issues linked to fake CH340G chips.**

If your arduino is not recognized anymore by simhub or you can't use it you might be victim of a fake CH340G chip.

Recently (April 2023 and november 2024) a driver update delivered through windows update is breaking some fake CH340G chips (this chip is used to emulate an USB serial port to communicate with the Arduino main MCU). 

In the context of SimHub use, a warning will appear in two cases when a CH340G chip is detected:

- In the arduino setup tool when a CH340G serial port is selected : 

![image](https://github.com/SHWotever/SimHub/assets/2207331/3b7d8b23-a225-4e78-b62e-d6516cb9cbaa)

- In simhub in case a device with this chip model is scanned and not recognized as a valid SimHub sketch. 

![image](https://github.com/SHWotever/SimHub/assets/2207331/547d6843-660e-4b20-ae48-201e04f8fc37)



# Am I concerned by this warning ? 

You might be concerned if  : 
- Your Arduino was programmed previously with the simhub sketch and is using the CH340G chip and is suddenly not working.
- Your Arduino can't be programmed anymore with the simhub sketch setup tool or the Arduino IDE and is using the CH340G chip or can't be recognised by Simhub despite having the correct sketch loaded.
 
You are not concerned if : 
- The serial port using this chip is intended for a different use than SimHub. In such case it's highly recommended to exclude it from scanning using the scan options : https://github.com/SHWotever/SimHub/wiki/Troubleshoot-other-hardware-Serial-ports-conflicts . (Note : To clear the information message simply restart SimHub)

# How to recognize a fake CH340G chip ?

- The device will appear as a CH340 in the device manager : 

![image](https://github.com/SHWotever/SimHub/assets/2207331/760ecf63-00ad-484f-92eb-ca77c5aa0b60)

- Most of the counterfeit chips are coming unlabeled (it's a rectangular 16 pins chip) : 

![image](https://github.com/SHWotever/SimHub/assets/2207331/287f3dc5-e567-43ee-9ed5-09a95045dd3d)

- The driver 3.8.2023.2 (11/02/2023) or later is not working (anymore) for your Arduino :

![image](https://github.com/SHWotever/SimHub/assets/2207331/b6d58908-a668-40bf-88c2-868f1696a5f1)


# How to workaround issues with fake chips :

## Uninstall and block the specific driver update :

You can find a fix I assembled here to automate driver rollback and specific driver update blocking. To make it short it :
- Installs the 2019 driver
- Locates and uninstalls the 2023 driver
- Use windows update api to locate and block the drivers update specifically for the CH340 (Unfortunately the api does not give the driver version to be installed so any pending updates targeting CH340 will be blocked).

You can download it here : https://github.com/SHWotever/FakeCH340DriverFixer/

## Rollback to an older driver manually : 

Unfortunately since the incompatible driver is delivered through windows update it is harder to keep an older driver installed :
- Recommended : Block windows drivers update so the newest driver won't get installed automatically :
https://www.makeuseof.com/windows-stop-automatic-driver-updates (**note: while this is required to be able to install and keep the older ch340g driver but this will affect any of your future devices**)

- Reinstall an older driver here :  [01/30/2019, 3.5.2019.1 CH341SER driver](https://github.com/SHWotever/SimHub/files/11564977/CH341SER.zip)

## Buy an arduino(or arduino clone) using genuine chip.

The easiest way is to use genuine chips, it won't give you such issues. 

# Arduino Clone = Fake chips ??

It was important for me to make a focus about not doing any shortcuts about Arduino clones. 

Most clones are using perfectly genuine Chips. An Arduino clone is using the Open Source Arduino design (board design ...) and is perfectly genuine. Unfortunately some manufacturers are using fake chips to save a few cents and offer "cheaper" clones than legit clones. But this should not discourage you from buying more affordable arduino clones than their Arduino sold counterparts. 

Obviously buying Original Arduinos directly from the Arduino store will ensure you all the chips are genuine, that guarantee comes at a price.

