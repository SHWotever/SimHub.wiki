Sim Racing quickly ends with various situations where usb can fail during the activity. But with a good device and wiring management nothing can't be solved. 

**The various potential symptoms :**

- Screen quickly disconnecting and reconnecting
- Screen quickly disconnecting and reconnecting and being offseted (Vocore specific)
- Screen freezing and never reconnecting
- USB Sound cards or devices randomly disappearing when entering the game.
- Arduino randomly diconnecting
- Motion controller disconnecting in a middle of a session.

Note : Simhub motion is made to give you access easier to much a more reactive motion and the related EMI are likely not to be seen when making slower moves (IE : another software). 

**Quick well known issues list :**

- With a Vocore screen, screen get shifted : it's an usb instability
- With an USBD480 screen : display is jumping left and right, it's due to a bandwidth overload
- With USB sound cards/amplifiers (nobsound ...) : when entering the race a random device (wheel, mouse, another sound card ...) will disconnect : This is an USB endpoint overload
- Vocore MPRO version : early firmware versions were buggy, make sure to update it (see Vocore Firmware Update below)
- Motion error "a device attached to the system is not functioning", "access to the serial port XX is denied", "The port is closed". Sometimes it can only be recovered unplugging and plugging back the controller.

**What to review :**

- Make sure to have good USB shielded cables. 
- Make sure to have good usb hub or avoid it if possible (powered usb3 hubs are generally more reliable nowadays, but in case of issue make sure to put it out of the equation. 
- Keep cautious with USB spiral cables, they are cute, but  ... they are usually really lengthy and prone to issues.
- Keep away from EMI : motion, direct drive, amplifiers : route usb cables far away from those parasites generators.
- Still in the EMI isolation range : adding some ferrite cores, or using cables with them preinstalled can solve some issues (For instance DDUs installed on top of a direct drive base).
- Spread the load over multiple usb ports. This is particularly important for USB sound cards or USB screens, usb bandwidth is not infinite and overloading an usb root can lead to two major symptoms : 
    - Slow down in the best case 
    - Random devices disconnections (for instance a sound card, a mouse, or any random device can get disconnected)
- Proper grounding of the simulator or emi sources, you can find some guides about grounding here : 
  - https://support.gomezsimindustries.com/portal/en/kb/articles/understanding-emi-and-grounding
  - https://youtu.be/zaxRZ6Rl-Qw?si=vZi0F8kLTkabfmiu https://youtu.be/Lw0mvfodSmc?si=gxdmziPML8_Yoa4i
- If you bought a ready made combining screen and leds, it usually contains an usb hub inside, in this case make sure to contact the manufacturer to check this part and not void your warranty.
- Try to switch to an USB2 port
- Bios and usb (motherboard) drivers : some usb instabilities can be triggered by a bad/obsolete BIOS or motherboard drivers, make sure to have everything up to date (warning motherboard bios update is a technical manipulation to be done at your own risks)

**Arduino specific :**

Arduino being DIY by nature, faulty hardware (motor shields, power source, insufficient power etc ...) or soldering can cause disconnects.

**Vocore Firmware Update**

- Go to https://vocore.io/screen.html
- Download the `latest Driver, Firmware, Tools` : https://vocore.io/misc/v2scrctl-release.zip
- Decompress
- Start v2scrctl\v2scrctl.exe
- Let the screen connect and click upgrade 
- ![image](https://github.com/user-attachments/assets/5df08892-d066-49b1-8d58-d0c4df243820)




