Sim racing often encounters USB-related issues during use. However, with proper **USB handling and wiring practices** (like grounding and EMI isolation), most problems can be avoided or resolved.



## Common Symptoms

- **Screen-related issues:**
  - Screen rapidly disconnecting and reconnecting  
  - Screen disconnecting/reconnecting and appearing misaligned *(Vocore-specific)*  
  - Screen freezing and failing to reconnect  

- **Audio and peripheral issues:**
  - USB sound cards or other USB devices randomly disappearing when launching the game  

- **Motion controller, controller, and microcontroller issues:**
  - Motion controller disconnecting mid-session  
    > ⚠️ **Note:** SimHub Motion is designed to deliver very responsive feedback, which may expose EMI-related issues that are less noticeable with slower-moving platforms (e.g., when using other software).
  - Arduino randomly disconnecting during use

- **Devices disconnecting when changing game or increasing FFB :**  
  - This often correlates with increased EMI (due to different FFB shape or torque) or connector stress, which can reveal underlying weaknesses in the USB setup.

## Known Issues and Causes

- **Vocore screen shifts**:  
  Caused by USB instability  

- **USBD480 display jittering**:  
  Typically due to USB bandwidth overload  

- **USB sound devices (e.g., Nobsound amplifiers)**:  
  Can cause random disconnections (e.g., wheel, mouse) when entering a race—usually due to USB endpoint overload  

- **Vocore MPRO**:  
  Early firmware versions were unstable—make sure your device is updated (see section *Vocore Firmware Update*)  

- **Motion errors** such as:  
  - “A device attached to the system is not functioning”  
  - “Access to the serial port XX is denied”  
  - “The port is closed”  
  - "The write timed out.".  
  These may only be resolved by unplugging and reconnecting the affected controller.


## USB Best Practices for Stability

The following tips apply broadly to sim racing setups and any USB-intensive environment. Implementing even a few can significantly reduce random disconnects, noise issues, or bandwidth overloads.

> ⚠️ **Important Reminder:**  
> The device showing issues isn’t always the source.
> Power noise or EMI from any nearby device — even non-USB (like amplifiers or motion hardware) — can disrupt USB stability.
> Always review the full electrical environment, not just the USB chain.

- **Use high-quality shielded USB cables**  
  Cheap or unshielded cables are more susceptible to EMI and signal loss. Prefer short cables (ideally under 1.5m).

- **Avoid USB spiral cables**  
  They may look nice, but they are often overly long and prone to performance issues.

- **Minimize EMI exposure**  
  Keep USB cables away from high-interference sources such as:  
  - Motion actuators  
  - Direct drive motors  
  - Audio amplifiers

- **Use ferrite cores**  
  Ferrite beads suppress high-frequency interference.  
  Either add them to existing cables or use cables that come pre-equipped — especially helpful for devices mounted near EMI sources.

- **Distribute USB load across multiple ports**  
  Don't overload a single USB controller. Spread high-bandwidth devices like USB sound cards and displays across different ports or controllers.  
  Overloading can lead to:  
  - Performance slowdowns  
  - Random disconnections (mouse, wheel, audio devices, etc.)

  If you are still "too short" in USB bandwidth, adding an additional USB PCIe card is a very good way. Hubs only shares the capacity while a card adds capacity.

- **Use powered devices and hubs when possible**  
  Devices that power themselves (screens, amps) are more stable. If you use hubs, ensure they are powered and connected directly to the motherboard.

- **Avoid daisy-chaining USB hubs**  
  Even with powered hubs, chaining them can cause timing or power issues. Always plug hubs directly into the PC.

- **Avoid front panel USB ports for sensitive devices**  
  These ports often have longer, thinner internal wiring and are more susceptible to EMI. Use rear motherboard ports instead.

- **Try using USB 2.0 ports for some devices**  
  Some devices (especially older ones or Arduinos) are more stable on USB 2.0 ports than on USB 3.0 or 3.1.



- **Check simulator and device grounding**  
  Improper grounding is a major source of EMI. Refer to these resources:  
  - [Gomez Sim Industries EMI and grounding guide](https://support.gomezsimindustries.com/portal/en/kb/articles/understanding-emi-and-grounding)  
  - [YouTube Guide #1](https://youtu.be/zaxRZ6Rl-Qw?si=vZi0F8kLTkabfmiu)  
  - [YouTube Guide #2](https://youtu.be/Lw0mvfodSmc?si=gxdmziPML8_Yoa4i)

- **Prebuilt screen + LED combo devices**  
  These often include an internal hub. If problems occur, contact the manufacturer rather than opening it — opening the device may void your warranty.

- **`[Advanced]` Update BIOS and motherboard USB drivers**  
  Outdated firmware or drivers can cause subtle USB issues. Be cautious with BIOS updates — always follow the manufacturer's instructions and understand the risks involved.

  >⚠️ However, in some cases, updates may introduce regressions or new bugs. If the issue appeared after a BIOS or chipset driver update, consider rolling back if possible.  

- **`[Advanced]` Disable USB power-saving features in Windows**  
  Go to **Device Manager → USB Root Hub → Power Management**, and uncheck:  "Allow the computer to turn off this device to save power"  

  >⚠️ This changes how your system manages USB power globally. It may reduce power efficiency or increase idle power consumption.

- **`[Advanced]` Disable USB selective suspend**  
  In **Control Panel → Power Options → Advanced settings → USB settings**, set **USB selective suspend** to **Disabled**.  

  >⚠️ This affects all USB devices and can prevent the system from suspending inactive ports. Only recommended if you experience persistent disconnects not resolved by hardware fixes.



## Arduino-Specific Tips

Arduino projects are DIY by nature, and disconnects may come from:

- Faulty or poor-quality motor shields  
- Weak or unstable power sources  
- Bad solder joints or loose connections  

## Vocore Firmware Update

- Go to https://vocore.io/screen.html
- Download the `latest Driver, Firmware, Tools` : https://vocore.io/misc/v2scrctl-release.zip
- Decompress
- Start v2scrctl\v2scrctl.exe
- Let the screen connect and click upgrade 

 ![image](https://github.com/user-attachments/assets/5df08892-d066-49b1-8d58-d0c4df243820)




