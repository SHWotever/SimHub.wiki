# Getting started with the SIMHUB STANDARD ARDUINO PRO MICRO LEDs sketch 

## Introduction

This firmware (arduino pro micro sketch) is intended for small productions of commercial leds/matrix based devices.  It is compatible with ATmega32U4 with Arduino bootloader (Arduino pro micro, Arduino leonardo). It is intended to simplify end user device usage (at the price of a little more configuration while building the firmware.)

This requires a dedicated PID/VID so SimHub can recognize the device without requiring the user to choose the serial port. 
That's why this firmware can't run on any standard arduino uno, arduino nano or arduino mega.

The sketch is a skeleton giving all the minimal code to make the leds work, other features like controller etc, can be added on your side.
In order to port this protocol to another platform you can refer the the protocol as found in `protocol.h`.

Overall using this sketch is not the only way to do and is not intended to constrain manufacturers, if you are building your commercial device and have already done your firmware, want a deeper integration etc ... Please contact me at https://www.simhubdash.com/simhub-contact/ so we can evaluate the possibilities.


## Sketch features overview

The sketch supports :

- Up to 4 RGB LEDS strips (WS2812B Neopixels and/or PL9823), 
  - Each strip can have its direction reversed. Ideally LEDS must be ordered in end user logic (telemetry LEDS then buttons …)
  - Leds can be organized in buttons or telemetry leds and reordered.

- One WS2812B 8x8 Matrix
  - With various physical layouts pre-implemented.

- 25KHZ Fans or custom implementation (**At this date the Simhub UI does not supports them yet**).

- Upload/Wipe protection
  - To reduce unwanted flashes, sketch offers a basic upload lock security. Upload will be locked after 15 seconds (can be customized) after the device is 
plugged. This can be unlocked by sending either the upload unlock command or unplugging/plugging the device.

- Automatic detection
  - Thanks to the USB signature (name and PID VID) the device can be recognized as compliant and scanned automatically.
  - Various built in combinations are available
    - DEVICETYPE_LEDS_PLUS_VOCORE = Led device + VOCORE
    - DEVICETYPE_LEDS_PLUS_USBD480 = Led device + USBD480
    - DEVICETYPE_LEDS_PLUS_MONITOR = Led device + a windows monitor (HDMI etc ...)
    - DEVICETYPE_MATRIX = Single matrix device
    - DEVICETYPE_MATRIX_PLUS_LEDS = Single matrix device associated with one or more led strips
    - DEVICETYPE_FANS = Fan device (**Not implemented yet in SimHub**)

## Getting Started

### Preparation 

- Make sure your target Arduino is not used already
  - Disable any devices in simhub which may already use it
  - Recommended : Disable the arduino feature

- Open the firmware builder
  - To open the firmware builder, go in the add new device dialog and click on Create standard device firmware

    ![image](https://github.com/SHWotever/SimHub/assets/2207331/e0ae443b-3259-4a6e-93ef-a3ce7b2fbbea)

- Configure your firmware 
  
**Automatic detection**

![image](https://github.com/SHWotever/SimHub/assets/2207331/c389cb91-628d-451c-bcb0-e627994da46d)

Points of attention :
- Device type : must be set to the kind of device you want, unspecified will require it to be configured manually
- Picture URL : make sure to host your picture on a reliable host. A Github repo should give a good reliability if you don't have other solutions.
- When automatic detection is enabled the USB name will get a prefix added (`SHd,`) which will be used to safely recognize and scan those devices without interfering with any other serial based hardware on your system)

**USB Definition**

![image](https://github.com/SHWotever/SimHub/assets/2207331/2442e502-e3a1-4f30-9824-aef97e2337ee)

If you are building your own personal device you can use a randomly generated PID/VID, otherwise make sure to have one per device model.
Buying a whole VID is outrageously expensive and primarily allow you to show legally the USB compliant logo on your device. 
You can buy a guaranteed to be unique PID/VID at MCS : https://www.mcselec.com/index.php?page=shop.product_details&product_id=92&option=com_phpshop

Points of attention :
- Don't forget that simple rule : One PID/VID couple = one "product/model"



**Upload protection**

![image](https://github.com/SHWotever/SimHub/assets/2207331/3f9859d8-8594-46c8-bde1-177e89631e00)

Protect your users from bad manipulations, once your device is ready using the upload protection will help to protect against unwanted firmware wipes.
While this "lock" is not meant to be bullet proof, it seriously reduces the chances of flashes.

**Led strips setup**

![image](https://github.com/SHWotever/SimHub/assets/2207331/4b2d5b52-7bfb-4920-85da-16c7f2bad846)

Points of attention : 
- Take care of the maximum power draw, you can lock the maximum brightness either for eye comfort or power. **Warning** : a too low brightness will also reduce the color depth and accuracy

**LEDs Roles**

![image](https://github.com/SHWotever/SimHub/assets/2207331/ac44cd7a-07b7-48a2-b3d7-d77071d0b0a2)

All the leds can be grouped and or splitted either as buttons (including static lighting feature and default color)

**8x8 Matrix**

![image](https://github.com/SHWotever/SimHub/assets/2207331/3a112623-f9cb-4fb2-9b7d-e6a40398fe56)

Points of attention : 
- Like leds take care of the maximum power draw, you can lock the maximum brightness either for eye comfort or power. **Warning** : a too low brightness will also reduce the color depth and accuracy

## Compiling or exporting

**No matter the options you retain, always double or triple check that the serial port used to flash is the one of your target device (unplug everything else). If you wipe the firmware of the wrong device this can't be reverted !**

### Built in compilation and flash 

If you don't plan any further customizations, you can click on `build and flash`. the configuration will be saved for later customizations if needed.

### Built in compilation and export

If you want to customize the firmware, `build and export`
To guarantee the firmware "consistency" a compilation will occur, then the firmware source will be exported as zip including all the required dependencies. See the next chapter about how to compile the firmware yourself including the required USB signature configuration.

## Compîle yourself firmware after customization 

### Environment installation
- Install a legacy Arduino IDE 1.8.X (https://www.arduino.cc/en/software)

### Adding a custom board to the Arduino IDE with your PID/VID

- Go into the Arduino IDE installation folder and inside the hardware\arduino\avr folder (ie : C:\Program Files (x86)\Arduino\hardware\arduino\avr on a standard installation) 
- Make a backup of the boards.txt file
- Open the notepad as an administrator and edit the “boards.txt” file and add to the content of the boards.txt provided in the firmware export

- Save the file

### Uploading  the sketch 

- Choose your board in the boards menu (NB : See annexes if the custom  board is not visible)

![image](https://user-images.githubusercontent.com/2207331/213188072-3c3e77aa-0f93-42a6-918c-ebeeefdc565a.png)

- Select the serial port and upload

Notes : 
-	If upload protection was enabled to upload once again the sketch, unplug/plug back the board to allow upload (see Upload protection settings in sketch), or you can use the provided utility.
-	After the first upload, device serial port name will change (as it is linked to the PID/VID)

## Testing and maintenance utility

A little testing utility is accessible from the firwmare builder menu : 

![image](https://github.com/SHWotever/SimHub/assets/2207331/01876a4a-48f3-4742-b4d4-03cb7cc93a87)

![image](https://github.com/SHWotever/SimHub/assets/2207331/3a6d6f80-2592-458f-876e-cc04324f81ea)


## Adding the device inside simhub

- In the device section click on add device, the device will be recognized automatically

## Annexes

### Troubleshooting: Custom board is not visible in Arduino IDE

If the board does not show please verify that you got the board correctly added. You might also need to clear arduino cached files.

-	Go into Arduino IDE preferences and get the settings directory (here  : C:\Users\Nicolas\AppData\Local\Arduino15) 
 
![image](https://user-images.githubusercontent.com/2207331/213194737-5fef0680-fb88-4738-966e-cfd9349f7318.png)

-	Make a backup of the folder
-	Remove all subfolders.
-	Restart the IDE


### Protocol reference

see protocol.h in the firmware.

#### Unlock upload

- Send `(0xFF)(0xFF)(0xFF)(0xFF)(0xFF)(0xFF)unlock`
- Reply: `Upload unlocked\r\n`

Note: supporting this instruction is not mandatory to get SimHub working.

![image](https://user-images.githubusercontent.com/2207331/213195090-bb314d8d-ad9c-4fad-b3b5-51fcc467d876.png)

