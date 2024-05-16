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

- One WS2812B Matrix
  - With various physical layouts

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
- Take care of the maximum power draw, you can lock the maximum brightness either for eye comfort or power. **Warning **: a too low brightness will also reduce the color depth and accuracy

**LEDs Roles**
![image](https://github.com/SHWotever/SimHub/assets/2207331/ac44cd7a-07b7-48a2-b3d7-d77071d0b0a2)




## Compîle yourself firmware after customization 


### Environment installation
- Install a legacy Arduino IDE 1.8.X (https://www.arduino.cc/en/software)

![image](https://user-images.githubusercontent.com/2207331/213187070-c1a2f190-67e9-44b0-aabb-e41e9a3ef50d.png)

### Adding a custom board to the Arduino IDE with your PID/VID

- Go into the Arduino IDE installation folder and inside the hardware\arduino\avr folder (ie : C:\Program Files (x86)\Arduino\hardware\arduino\avr on a standard installation) 
- Make a backup of the boards.txt file
- Open the notepad as an administrator and edit the “boards.txt” file and add to the end the following section

- Save the file

### Configuring the sketch

- Open the Arduino IDE and open the `ProMicroSimhubStandardLedDriver.ino` sketch and review all the settings to match your device (Led strip settings are repeated 4 times).

```c
//-------------------------
// ------- General sketch informations
//-------------------------
// This sketch is delivered as simple SimHub compatible arduino pro micro leds driver. 
// See joined documentation for details about using it.

//-------------------------
// ------- Upload protection settings
//-------------------------
// Set to 1 to enable upload protection, upload from arduino IDE will be disabled after the specified delay (UPLOAD_AVAILABLE_DELAY),
// This can be unlocked using one of the following ways :
// - by unplugging/plugging back the arduino, upload will be enabled for the defined time.
// - by sending the magic string on the serial port : (0xFF)(0xFF)(0xFF)(0xFF)(0xFF)(0xFF)unloc
#define ENABLE_UPLOAD_PROTECTION 1
// Delay (in ms) after the arduino startup (plug/unplug/reset) where the upload will be available, after this delay upload will be locked.
#define UPLOAD_AVAILABLE_DELAY 15000

//-------------------------
// ------- LED STRIP X Settings
//-------------------------
// How many leds on this strip? Set to 0 to disable.
#define STRIP1_RGBLEDCOUNT 39
// Data pin
#define STRIP1_DATAPIN 6
// 0 left to right, 1 right to left
#define STRIP1_RIGHTTOLEFT 0
// Strip type (NEOPIXEL = WS2812B compatible, PL9823 = PL9823)
#define STRIP1_TYPE NEOPIXEL

``` 
TIP : Don’t enable upload protection (ENABLE_UPLOAD_PROTECTION) in the first stages so you can work conformably with Arduino IDE.

### Uploading  the sketch 

- Choose the previously created “Custom Atmega32U” in the boards menu (NB : See annexes if the custom  board is not visible)

![image](https://user-images.githubusercontent.com/2207331/213188072-3c3e77aa-0f93-42a6-918c-ebeeefdc565a.png)

- Select the serial port and upload

Notes : 
-	If upload protection was enabled to upload once again the sketch, unplug/plug back the board to allow upload (see Upload protection settings in sketch), or you can use the provided utility.
-	After the first upload, device serial port name will change (as it is linked to the PID/VID)

## Testing and maintenance utility

Sketch comes with a testing and update utility, it allows to quickly test the device. 

![image](https://user-images.githubusercontent.com/2207331/213383937-bb69f6f2-01c4-48b0-9149-b5a08185e481.png)

Once the serial port is selected PID and VID of the target device get recalled so you can check it’s correctly taken into account.

### Device maintenance commands

- Unlock upload : Will disable the upload protection until the next board reboot. 
- Get protocol version : reads the protocol version, should be SIMHUB_1.0
- Read leds count : gives back how many leds in total are configured on the board.
- Show XXXX/Clear all leds : Allows to quickly test the leds.

### Firmware update 

Once your firmware is ready it can be exported using the Arduino IDE 

![image](https://user-images.githubusercontent.com/2207331/213198716-766c5069-53e8-4d53-9fee-54304d061483.png)

Two files ProMicroSimhubStandardLedDriver.ino.leonardo.hex and ProMicroSimhubStandardLedDriver.ino.with_bootloader.leonardo.hex will be generated in the sketch folder.

![image](https://user-images.githubusercontent.com/2207331/213384139-7734e051-e879-4468-b77b-1e000cc098fd.png)

Take the ProMicroStandardLedDriver.ino.leonardo.hex **(Caution : Never use the  with_bootloader version)**

You can now upload it using the testing utility:

![image](https://user-images.githubusercontent.com/2207331/213384215-0d20fb02-f954-4ae2-93e1-cadb64f8a832.png)

![image](https://user-images.githubusercontent.com/2207331/213384314-84de2243-1d61-4421-a5fa-4e596a52c786.png)

## Adding the device inside simhub

- In the device section click on add device, then on the bottom left click on create a standard device

![image](https://user-images.githubusercontent.com/2207331/213193697-03702bd2-b685-4ac7-9eda-8c459eb29c78.png)

![image](https://user-images.githubusercontent.com/2207331/213193840-3e60f11f-ec71-4398-bf30-19f9057777fd.png)

- Choose the combination you want to use :

![image](https://user-images.githubusercontent.com/2207331/213193974-ddd0ce25-b773-4684-b98b-497c21987464.png)

- Configure the PID/VID choosen while building the firmware so Simhub can find automatically the serial port and click apply :

![image](https://user-images.githubusercontent.com/2207331/213391323-ba129e81-38ad-495d-b47a-62e9ce783aeb.png)

- The device should now connect (if you had the arduino support enabled, you might need a simhub restart)

## Sharing your device definition

- Lock the USB settings so they can't be changed anymore :

![image](https://user-images.githubusercontent.com/2207331/213197100-d7073041-b19e-473a-9567-4dead0be62d1.png)

- Set a picture for your device (ideally with a transparent background)  :Right click on the picture and click on replace picture
- Define your device name : click on rename device
- Export your device (click on export device settings)

You can now use this file along your device. It contains all the settings (leds profiles ....)


## Annexes

### Troubleshooting: Custom board is not visible in Arduino IDE

If the board does not show please verify that you got the board correctly added. You might also need to clear arduino cached files.

-	Go into Arduino IDE preferences and get the settings directory (here  : C:\Users\Nicolas\AppData\Local\Arduino15) 
 
![image](https://user-images.githubusercontent.com/2207331/213194737-5fef0680-fb88-4738-966e-cfd9349f7318.png)

-	Make a backup of the folder
-	Remove all subfolders.
-	Restart the IDE


### Protocol reference

Serial communication: `115200bps`, `DTR = ON`, `RTS = ON`
Replies are terminated by `(0x0d)(0x0a)` (`\r\n`)

#### Unlock upload

- Send `(0xFF)(0xFF)(0xFF)(0xFF)(0xFF)(0xFF)unlock`
- Reply: `Upload unlocked\r\n`

Note: supporting this instruction is not mandatory to get SimHub working.

![image](https://user-images.githubusercontent.com/2207331/213195090-bb314d8d-ad9c-4fad-b3b5-51fcc467d876.png)

#### Protocol version

- Send `(0xFF)(0xFF)(0xFF)(0xFF)(0xFF)(0xFF)proto`
- Example reply: `SIMHUB_1.0\r\n`

Note: SIMHUB_1.0 is the current protocol version.

![image](https://user-images.githubusercontent.com/2207331/213195217-5ee03a45-eff1-4d30-b352-6351165a76ac.png)

#### Get led count

- Send `(0xFF)(0xFF)(0xFF)(0xFF)(0xFF)(0xFF)ledsc`
- Example reply: `32\r\n`

![image](https://user-images.githubusercontent.com/2207331/213195315-9077f369-e93f-427f-b860-95c8bc65d613.png)

#### Send led data
- Send `(0xFF)(0xFF)(0xFF)(0xFF)(0xFF)(0xFF)sleds(RL1)(GL1)(BL1)(RL2)(GL2)(BL2) .... (0xFF)(0xFE)(0xFD)`
- Reply: N/A

Note: message is terminated by a 3 bytes constant (`(0xFF)(0xFE)(0xFD)`) so a basic message integrity check can be done

![image](https://user-images.githubusercontent.com/2207331/213195455-2bd2730f-10d9-49b6-ba35-4611029c9de3.png)


