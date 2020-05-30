# Introduction

**This procedure have not been tested and is only based on observations. It will void you warranty give it a try at your own responsibilities ;)**

**After the Simhub sketch upload SRS software won't work anymore with it.**

# Migration

The SRS wind uses an arduino nano as heart of the box. Based on my observations it generates a standard 25khz PWM signal on pins 9 and 10. 

Based on this you simply need to upload the simhub sketch (see [arduino configuration](https://github.com/zegreatclan/SimHub/wiki/Arduino--Setup)) with PWM fans enabled on the 9 and 10 pins.

![](https://i.imgur.com/DZfyO4o.png)

When done, the arduino will be converted to simhub, you can now configure it like any shake it devices, see : 
https://github.com/SHWotever/SimHub/wiki/ShakeIt-V3-Motors---Output-Configuration

Do not hesitate to share with me if you migrated successfully on [discord](https://discord.gg/nBBMuX7) or on the [contact form](https://www.simhubdash.com/simhub-contact/) .