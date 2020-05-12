ShakeIt allows you to use many hardware 

- Fans or vibration motors using arduino (motor shield V2, monster moto, pwm ...) **up to 12 channels**
- Gametrix pads
- Forcefeel pad
- Fanatec pedals motors (usb only)

# Add and enable wanted effects 

- Add effects using "add effect" 

    ![](https://i.imgur.com/2jH1Duz.png)

- Enable wanted effects 

    ![](https://i.imgur.com/epa4uPo.png)
# Configure volume

Default gain settings are made to start with any hardware at a safe speed/power.But when using fans you will probably want to make them run at their maximum speed :
- Set the global volume to 100%

    ![](https://i.imgur.com/pPQYhH7.png)
- Set the effect volume to 100%

    ![](https://i.imgur.com/bPDWo70.png)

You can read more about gain control here : https://github.com/SHWotever/SimHub/wiki/ShakeIt-V3-Effects-configuration#gain-control

# Enabling outputs and configuring them

In the Shake It plugin go on "Motors output" and enable the output used  :

![](https://i.imgur.com/MbliSNB.png)

# Select effects channel allocation

Simply enable or disable each effect on the wanted channel :
 
![](https://i.imgur.com/97pdav1.png)

NB : For clarity only effects added to the current profile are available for configuration

### Fine effects balance

You can balance each effect on each channel by enabling "Show per effect gain":

![](https://i.imgur.com/Oj10J3n.png)

## Configuring outputs behaviours :

Each device reacts sensibly differently (latency, minimum voltage to start, to tune this you can access per device settings :

![](https://i.imgur.com/MUdIu8P.png)

![](https://i.imgur.com/uJM2V8I.png)

- Threshold (remove smallest effects) : minimum effect to start the output on the device (from 0 to 100), 
     - Example : A threshold of 20 will remove any outputs from effects below 20%, so 20 - 100% will be outputed as 0 - 100% on the motors
- Minimum force (raise output for smallest effects )  : minimum force when the output is started, this is intended to balance devices not starting or too weakly at low voltage/output
     - Example : A mimimum force of 20% will transform 0 - 100% effects to 20% - 100% to ensure than smallest effects are felt.

NB : Minimum force is applied **AFTER** the threshold,

A typical configuration is to set the threshold at half of the minimum force. 

