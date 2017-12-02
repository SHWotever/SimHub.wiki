# Important Notes

Only AC provides Turbo data,
If turbo is not available in the game or the car, Simhub will then fallback to Engine Torque (PCars only), then to throttle pedals (any game with throttle pedal data)

Only this special model have been tested https://www.aliexpress.com/item/LED-Colorful-Universal-tachometer-2-5-60mm-Defi-BF-Oil-Pressure-Gauge-Auto-Gauge-Meter-Car/32706095650.html?spm=a2g0s.9042311.0.0.TWtV3w

# Limitations

The boost gauge may not reach 2kpa due to the arduino signal slightly below 5V. On my particular gauge I reach 1.75-1.8kpa.

# Components

- After market boost gauge (this is the one I used : https://www.aliexpress.com/item/LED-Colorful-Universal-tachometer-2-5-60mm-Defi-BF-Oil-Pressure-Gauge-Auto-Gauge-Meter-Car/32706095650.html?spm=a2g0s.9042311.0.0.TWtV3w , Other models have not been tested)
- Arduino - 1 pcs
- Wires
- 12V Power supply - 1 pcs - 500mA power supply should be enough.

# Wiring

NB : If you don't use the default pin (D5) please ensure to use a PWM Pin.

![](https://i.snag.gy/1mdcTY.jpg)

# Arduino Setup 

See : https://github.com/zegreatclan/AssettoCorsaTools/wiki/Arduino--Setup

# Calibration

Follow the steps given into arduino plugin :
![](https://i.snag.gy/5Ijqnh.jpg)