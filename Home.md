# SimHub general
- Downloads : [RaceDepartment](http://www.racedepartment.com/downloads/simhub-diy-sim-racing-dash.10252/) or [Mirror](http://www.simhubdash.com/downloads/)
- [SimHub troubleshooting](https://github.com/zegreatclan/AssettoCorsaTools/wiki/SimHub-Troubleshootings)
- [TroubleShoot Serial Ports conflicts with other hardware (button box, wheel ...)](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Troubleshoot-other-hardware-Serial-ports-conflicts)

# Supported games and data

- [Games config and troubleshooting](https://github.com/zegreatclan/AssettoCorsaTools/wiki/SimHub-Basics----Games-config-and-troubleshooting)




# Arduino support

![](https://i.snag.gy/jH9tAk.jpg)

- [Arduino Setup](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino--Setup)
- [Multiple arduino support](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino-Multiple-devices-support)
- [TM1638 7 segment display with optionnal leds](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino-Tm1638-Display-Wiring)
- TM1637 7 segment display
- MAX7219/MAX7221 7 segment display 
- [MAX7219/MAX7221 7 segment matrix](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino-MAX7219-Matrix-Wiring)
- [WS2812B RGB Leds](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino-WS2812b-RGBLEDS--Wiring-Setup)
- [20x4 LCD wiring and configuration](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino-20x4-I2C-LCD)
- [Arduino SSD1306 0.96" Oled I2C](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino-SSD1306-0.96%22-Oled-I2C)
- [After Market Tach Gauge](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino-After-Market-Tach-support)
- [After Market Boost Gauge](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino-After-Market-Boost-Gauge)
- [After Market Speedo](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino-After-Market-Speedo-support)
- [Press buttons](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino-Press-Buttons)
- [ShakeIt Vibration motors](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino-Shake-It)
- [Custom Arduino hardware support](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Custom-Arduino-hardware-support)
- [TroubleShoot Serial Ports conflicts](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Troubleshoot-other-hardware-Serial-ports-conflicts)

# Tactile Feedback and Wind Simulation 
- [ShakeIt for vibration motors](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino-Shake-It)
- [ShakeIt for wind simulation](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino-ShakeIt-Wind-simulation)
- [ShakeIt for bass shakers](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Shake-It-for-bass-shakers)

# Nextion support

![](https://i.snag.gy/cTomif.jpg)

- [Nextion wiring and upload](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Nextion-Display)
- [Nextion wiring through an Arduino Micro with optionnal leds and gamepad support](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Nextion-Display#wiring-nextion-through-an-arduino-micro)
- [Installing a legacy template (HMI + HMISTRUCT + .ini files)](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Nextion-Display---Installing-a-legacy-template)
- [Installing an editor template (new version : HMI + HMISTRUCT + .hmijmap files)](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Nextion-Display---Installing-an-%22editor%22-template)
- [Template creation using mapping editor](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Nextion-Display---Template-creation-using-mapping-editor)
- [Migrating legacy templates to editor templates](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Nextion-Display---Migrating-legacy-templates-to-editor-templates)
# Dash Studio

- [Introduction](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Dash-Studio)
- [Tutorial](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Dash-Studio---Creation-Tutorial)
- [DashStudio Bindings](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Dash-Studio---Bindings)
- [Keyboard Shortcuts](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Dash-Studio-Designer-Shortcuts)
- [Dash Studio Overlays](https://github.com/zegreatclan/AssettoCorsaTools/wiki/Dash-Studio-Overlays)

# Additional plugins



## Joystick plugin

_The `Joystick plugin` must be activated prior to it's utilization_

`Joystick plugin` allows to manage inputs of DirectInput gamepads/joysticks/wheels
 
When enabled you can use your device to trigger actions in SimHub (ie : changing current screen)

## Audio Control Plugin

_The `Audio Control Plugin` must be activated n the settings panel prior to it's utilization_

Audio control plugin provides ability to get audio data from the current sound card, audio peak and simple FFT data (frequency data). It also allows to trigger a sound using SimHub events mappings

### Exposed properties

![](https://i.snag.gy/ghPrdV.jpg)

### Play a sound

Add a mp3 file to the `Sounds` folder, restart SimHub, you can now map events or inputs to `AudioControlPlugin.Play_XXX`

![](https://i.snag.gy/EZrltY.jpg)


## Shell Plugin

`Shell Plugin` allows to add actions in SimHub pointing to anything which can be started by windows.

Examples : 
- Shortcut to a program
- Batch files
- AutoHotKey scripts
- ... much more ...
 
To add en entry copy it in the `ShellMacros` folder of SimHub, then restart SimHub, the new actions will be available in input and event mappings

![](https://i.snag.gy/xMSuNW.jpg)

## Keyboard Emulator Plugin

_The `Keyboard Emulator Plugin` must be activated n the settings panel prior to it's utilization_

The `Keyboard Emulator Plugin` allows you to bind any supported SimHub inputs (Joystick, TM1638 buttons, arduino buttons) on a keyboard combination.

> NB : for more complex cases, such as keyboard macro, you can use `Autohotkey` in combination of to the `Shell Plugin` 

 ![](https://i.snag.gy/UR7qap.jpg)

# Special thanks !

Thanks to @The Iron Wolf for it's amazing job on RF2 plugin : https://github.com/TheIronWolfModding/rF2SharedMemoryMapPlugin

Thanks to nlhans and funbit for ETS2/ATS plugin : https://github.com/Funbit/ets2-telemetry-server / https://github.com/nlhans/ets2-sdk-plugin

Thanks to Dan Allongo for RF1 plugin : https://github.com/dallongo/rFactorSharedMemoryMap