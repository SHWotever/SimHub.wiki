# Ambient lights

Please note : This feature is experimental as available "as is".

## Enabling the plugin

Go into Left menu > Add and remove features and enable the plugin

<img width="905" height="422" alt="image" src="https://github.com/user-attachments/assets/34fc6f3c-5249-48b4-85c5-1f1cf1839ed0" />


## Supported effects

- Simhub can send "ambient light" (screen area average color) for each of the available light area 
- It's possible to mix or replace the colors with direct effects (Flags, spotter ....)

## Supported hardware

- Standard Adalight
- Some simple bluetooth flood lights 
- Some govee lights
- Razer chroma integration
- Philips HUE entertainment

### Adalight support.

Simhub supports adalight compatible through its dedicated plugin. More informations about building an adalight device : 

- https://learn.adafruit.com/adalight-diy-ambient-tv-lighting  : Adafruit guide
- https://github.com/adafruit/Adalight : Original adalight code
- https://github.com/dmadison/Adalight-FastLED : WS2802B compatible code

### Bluetooth Lights

Bluetooth flow lights powered by the Happy Lighting app (https://play.google.com/store/apps/details?id=com.xiaoyu.hlight&hl=fr&gl=US) should work. There are many models and variations coming from China and it's not possible to give a detailed list of the compatible models. Overall please stick to flood lights. 

Example of tested device : https://www.amazon.fr/gp/product/B08VDBCJXC/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1

<img height="200" alt="image" src="https://github.com/user-attachments/assets/b2c98973-2f17-49be-bde9-3959f56d7a85" />
<br/>
<br/>

**Points of attention :**

- Make sure  the your computer is compatible with BLE devices (or buy a separate bluetooth dongle).
- Plug the flood lights
- **Make sure your phone/another computer is not connected to the lights.**

### Govee Lights

Since simhub 8.3.0 "dreamview" compatible govee lights are supported.

- Your device must be "dreamview" compatible : see compatibility list while adding a govee light In SimHub, some lights are not standard, and may not be compliant even if showing dreamview compatibility in the box :
<img width="645" height="266" alt="image" src="https://github.com/user-attachments/assets/26a7ea45-f0b2-4f23-8b7d-9f3a0aa56253" />

- Make sure to enable Lan control from the mobile app for each device you want to control. Devices must be connected to your home wifi.

Restrictions/known govee issues/FAQ :
- Only 10 independent segments maximum are available, no matter how many individual leds can be controlled from the app (it's a firmware issue)
- Sometimes the govee lights might no connect/respond : restart your network adapter or your computer to reset the network stack.
- Some lights 
- Some older govee lights referenced as compatible might be older hardware revisions and won't offer lan control option.
- Official Govee desktop FAQ : https://www.govee.com/desktop/FAQ
- don't forget to disable any external control (Govee app, Alexa/google home integration) those would conflict and trigger blinking behaviour

### Philips HUE

Simhub supports "entertainment" compatible Philips HUE (Using a bridge)

- Using the mobile app, configure one or more entertainment areas.
- When adding areas for the first time you will have to pair the bridge with SimHub

Restrictions/known issues/FAQ :
- There is a hard protocol limit to 12 lights per entertainment area
- Philips HUE uses a modified zigbee protocol which can get slower depending of how the lights are reachable
- Lights when controlled from an entertainment area are typically dimmer than simple direct lightning .

### Razer Chroma

Simhub now allows to control Razer Chroma compliant lights

<img width="470" height="350" alt="image" src="https://github.com/user-attachments/assets/1a33b2b5-a954-4f29-b4fe-2c7dbdb9e33c" />

Restrictions/known govee issues/FAQ :
- Razer chroma defines 5 areas for external lights (Chroma link), no matter of how many are plugged. Some areas might be also ignored by the target hardware
- All the other devices (Keyboard ...) are currently limited (by SimHub) to one color per device.
- Chroma link area splitting/spreading is defined by the manufacturer and can't be changed on the Simhub side
- Latency might be higher than most direct control

### About expanding support to other brands/models 
Since support possibilities for an unknown model are completely random (protected communications or integrated smoothing/transitions effects removing any interest for the ambient light purpose) I don't plan to add other brands. Those lights being already working and extremely affordable.

## How to

### How to add lights.

<img width="632" height="401" alt="image" src="https://github.com/user-attachments/assets/1066b6a4-cb94-4082-80e9-e3f2b78427c4" />

### Configure capture areas

#### To move and resize the capture areas, simply move them on the preview :

![RezieAreas](https://github.com/user-attachments/assets/f2916238-fb09-4f6b-a092-e37c51c859a2)

#### To focus a specific area, simply double click in the list (click done at the bottom when fininshed) :

![AreaFocus](https://github.com/user-attachments/assets/837e514e-3a89-4cfe-91ec-cdbe2ebee3f3)

#### You can group areas you want to keep synchronised, right click in the list and select the group (groups are per devices)

![AreaGroups](https://github.com/user-attachments/assets/f5970e9f-6549-4701-a2e2-ae13abcaeef4)


### Configure telemetry effects

Once all your lights added, go in color effects, here you can assign which area will receive effects, and which effect

#### Check `Use effects` and select a position :

<img width="887" height="644" alt="image" src="https://github.com/user-attachments/assets/8591e56a-c3d9-4056-ae4a-e67eddc4091e" />

#### Edit the effect profile

Click on edit profile

<img width="889" height="103" alt="image" src="https://github.com/user-attachments/assets/0ae60080-21c0-495e-8a08-fd120f27c0b2" />

Now all the effects coming out of the effect profile will be matched against the positions set previously

Each led position will be matched against the effects results.

<img width="992" height="311" alt="image" src="https://github.com/user-attachments/assets/b25d408a-30c0-457a-b85c-858c94fc3f3a" />


You can find a more extensive manual about leds profiles here : https://github.com/SHWotever/SimHub/wiki/LED-Editor-guide



