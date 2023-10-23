# Introduction

The control mapper plugin is designed to be an alternative to various "Joy to joy" solutions already available, but primarily focused on wheels hot swapping with the "keep it simple" philosophy, it allows to aggregate multiple wheels buttons / controllers to a single one allowing easy in game controller/wheel hot swapping.  
* Many simple use cases :
    * Wheel hot swapping : no matter if you have two or ten wheels, diy or commercial , wheel swapping dream is often broken by in game mappings to be done again 
    * Sequential shifter vs paddles ? you can have both ready to go.
    * Controllers limits ? ATS/ETS2 limits you to 4 controllers : one handbrake, one split shifter, one shifter, one wheel ... No room available anymore for your button box or any fancy controller you might still have.
* Some key features  
    * "role name" based mapping, because most wheels have many buttons nowadays who can remember what does "button 1" or "button 42" ? It allows to quickly add a new wheel based on names instead of numbers.
    * Multiple virtual controller options available to fit as best as possible your existing setup : 
        * Vjoy : as it is THE known software only solution for such cases, but it went so popular that it's maybe already busy for another software, and adding multiple Vjoy controllers is not always handled fluently by all games.
        * Arduino Pro micro / leonardo bridge: just plug one of those arduino boards and after a two clicks flash process, benefit of a driver less and conflict less virtual controller. 
    * A simple web interface accessible from your phone allows to do all your in game bindings avoiding tinkering with HIDHide and similar softwares to avoid double inputs.
    * SimHub internal actions bindings will use "roles" in priority allowing to bind actions independently of the actual device.

# Future evolutions and limitations
* Currently only buttons and POV's are supported, in a future update it's planned to get up to 6 axis mostly targeting wheels clutch paddles.
* To keep it robust it's not planned to support FFB in any way. when it comes to FFB the simplest the better ;) 
* XInput devices (XBOX one controller etc ...) won't work properly : it's a limitation of windows not sending inputs to background applications.
* Currently unique wheels when plugged through a base (thrustmaster ...) are not detected as separate devices, except for Simucube and Fanatec which are handled since SimHub 8.3.0.

# Get Started

## Enable the plugin 

- Go in SimHub settings/plugins and enable the Control Mapper plugin : 
![image](https://user-images.githubusercontent.com/2207331/219711674-0461d11a-eb3c-4b15-9f47-48e858b949de.png)
- Go back to games to apply the changes

## Choose your virtual controller solution 

You can choose either VJoy or an Arduino bridge (ATMEGA32U4 based : Arduino Leonardo or Arduino pro micro)

### VJOY

PROS : 
- The free software only solution. 
- A long term solution which does not have anything to prove today.

CONS : 
- Might conflict with existing apps (IRffb, Joystick Gremlin ...)
- Multiple VJoy controllers are not always gracefully handled by games
- VJoy broke a couple of times in the past after some windows updates. 
- Some software interferes with the installer and prevents it to work correctly and install the virtual controllers.

HOW TO :

* Install VJOY : (download is available here https://github.com/jshafer817/vJoy see releases on the right column) : 
* Open the "configure Vjoy" app
* Activate a Vjoy controller with 128 buttons

![image](https://user-images.githubusercontent.com/2207331/219711828-720f78eb-ae2e-495d-ba88-b6310bb4b4ad.png)

* In the control mapper plugin choose "VJoy" and set the target joystick :

![image](https://user-images.githubusercontent.com/2207331/219712177-15f0d125-5d51-48da-8055-f2281d57859b.png)

There you are you are ready for remapping !

### Arduino Pro Micro / Leonardo bridge

PROS : 

* A specifically tailored solution avoiding conflicts with VJOY
* It's a standard HID device not requiring any specific drivers and not risking to be broken after a window update.
* It uses a dedicated PID/VID which won't conflict with your existing arduino based devices.

CONS : 

* It's an hardware solution requiring a to throw a few bucks into an Arduino.
* it never comes with a case. You need to build a little case to protect it (bare electronic + metal of your rig => blue smoke ;) ) : 3D print, electric scotch, anything will be good as long as it is electrically protected.

I highly suggest to dig aliexpress for an USB-C updated version, Micro USB version is well known for usb port getting teared out.

HOW TO : 

* Get an "Arduino Pro Micro" or an "Arduino Leonardo"
* Plug it to your computer
* Unplug any other arduinos you might have to avoid flashing the wrong device 
* In the control mapper plugin choose "Bridge" and click on the flash button :

![image](https://user-images.githubusercontent.com/2207331/219714359-225666f8-a689-4b3f-90e1-5b308c8ef2d8.png)

* Select your Arduino serial port, **read the warning once again**, check that your agree and click on "Flash" :

![image](https://user-images.githubusercontent.com/2207331/219714488-e7ea1caa-78dc-4ece-891c-b7533c672100.png)

* Flashing process will take a few seconds 

![image](https://user-images.githubusercontent.com/2207331/219714860-be6778fe-51e5-42c9-a06a-84af9a5902d5.png)

* Click Ok, the device will now connect : 

![image](https://user-images.githubusercontent.com/2207331/219715008-30427bdc-6454-4c28-897a-a4f0589c0d70.png)

There you are you are ready for remapping !

## Configure your inputs

* Click on "assign roles" and review all the actions you want to be available, games will bind your controller based on button numbers, don't "move" a role (change the button number) after having it assigned in game :

![image](https://user-images.githubusercontent.com/2207331/219715777-3eb03b24-400b-431d-8b71-a8652a96106c.png)

## Add a controller 

* Add a controller 

![image](https://user-images.githubusercontent.com/2207331/219716158-819ed451-0386-4eac-a992-06a766f8da86.png)

* Click on Map controller :

![image](https://user-images.githubusercontent.com/2207331/219716246-2418bd14-0ebf-4364-a207-811fa1b9283f.png)

* You can now review all the actions and associate a button from the controller, when you are done, click on OK :

![image](https://user-images.githubusercontent.com/2207331/219716444-eaee9edd-b297-4ffa-bf69-58d7014af694.png)

## About "FN" feature

You can map a FN button on each controller, this button will be used to be able to double any input by pressing this button :
- Map the "FN" button, this button won't be usable directly
- On a role press the "FN" button you choose and another to map a secondary action :

![image](https://user-images.githubusercontent.com/2207331/227582467-4fbaa104-93f4-4ea9-b0ee-5137a4e1b0f7.png)




## Map your inputs in game

Most games won't bind buttons correctly when two devices are sending the inputs at the same time, it requires a little trickery to get past the input binding step ;)

* Take your phone, make sure it is on the same network as your computer and flash the QR code available in SimHub :

![image](https://user-images.githubusercontent.com/2207331/219717451-4235476c-9630-4aa8-a2b5-1b71c054d432.png)

It will open a simple page with a button per role, simply click on it to trigger the virtual controller and avoid the "double inputs" conflicts :

![image](https://user-images.githubusercontent.com/2207331/219717605-12070a78-5289-4332-8ab2-50d23047e260.png)

![image](https://user-images.githubusercontent.com/2207331/219718115-0cc03923-6f72-40e4-8b80-1cd49309287d.png)

It's now time to have fun !

NB : If the page don't show on your phone you can refer to the web access troubleshooting guide available here : https://github.com/SHWotever/SimHub/wiki/Troubleshoot-Dashstudio-Web-access

## Stream deck integration

Starting from SimHub 8.3.4 a new stream deck plugin is available allowing to trigger the virtual inputs.

- Start simhub
- Start stream deck
- In the control mapper screen, click on install plugin 

![image](https://user-images.githubusercontent.com/2207331/229837688-d04cdb6b-b7ff-4550-ab0b-ebcebde4fbf7.png)

- In the stream deck application you can now add the "Trigger control mapper role" action and select the role you want to trigger :

![image](https://user-images.githubusercontent.com/2207331/229838064-3e988aa0-182a-4ade-a0e2-7090d6915d5d.png)

![image](https://user-images.githubusercontent.com/2207331/229838217-154d16c7-eb8b-4794-b0c6-48656f11e936.png)

