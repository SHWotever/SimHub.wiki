# Components

- After market tachometer
- Arduino - 1 pcs
- TIP-120 Darlington Transistor - 1 pcs
- 2.2Kohm resistor - 1 pcs
- Wires
- 12V diode - 1 pcs 
- 12V Power supply - 1 pcs - My own tach consumption was measured to 130mA so any 500mA power supply should be enough.

# Wiring 

![](https://i.snag.gy/KQBVnb.jpg)

# Arduino configuration

The signal pin is supported exclusively on the digital pin 9 (D9)

- Open template filler and set tachometer enabled to "1"

 ![](https://i.snag.gy/G8DCXt.jpg)

- Save sketch

- Upload sketch using arduino IDE

# Configuration modes 

![](https://i.snag.gy/3QOtwY.jpg)

## Real mode

When configured in real mode the shown RPM will match sim RPM.

To enable real mode uncheck 'Always use tachometer full range'

## Full scale mode

When configured in full scale mode shown RPM will be stretched to the maximum tachometer RPM. 

To enable full scale mode check 'Always use tachometer full range'

In full scale mode it is possible to offset the real RPM to show a higher rpm value.
To show real rpm from 3000 to car max rpm on the tachometer using the full range, set '3' to tachometer zero offset

![](https://i.snag.gy/TRJ4gF.jpg)

# Side notes

- Speed of the tachometer is highly related to the tachometer itself
- Support inspired by https://www.xsimulator.net/community/threads/arduino-revburner-driving-a-tachometer.5906/
