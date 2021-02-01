# **[Please read : Nextion - End-of-support](https://github.com/SHWotever/SimHub/wiki/Nextion---End-of-support)**

# Upload the design

**Before uploading make sure SimHub is closed !**

## Open SimHub nextion editor 

![](https://i.imgur.com/F3Hhvt3.png)

## Open the design you want to upload

![](https://i.imgur.com/0dzoODI.png)

For the demo we will use one template of the BuToNz package (available in C:\Program Files (x86)\SimHub\NextionTemplate\BuToNz - Nextion Template Pack v1\4.3\599XX)

## Upload the design 

**[If you use an arduino micro instead of a TTL please refer to the specific upload instructions](https://github.com/zegreatclan/SimHub/wiki/Nextion-Display#uploading-nextion-template-through-arduino-micro)**

![](https://i.imgur.com/oyHj3K3.png)

Choose the com port if you know it and click "go" :

![](https://i.imgur.com/oIgQ1fh.png)

The design will now upload.

![](https://i.imgur.com/MMb6VfQ.png)

## Configure SimHub

### Copy the required files 

Coming with the template you will find two additional files (`.hmistruct` and `.hmijmap`) :

![](https://i.imgur.com/ZHRL2IX.png)

Copy these files into `C:\Program Files (x86)\SimHub\NextionTemplate` (these can be stored in a subfolder for a better organization as long as the two files are kept along)

![](https://i.imgur.com/26R1Ju8.png)

### Nextion settings

Restart simhub if it was running to take the new files into account

Then in nextion settings :
- 1 - Choose the template file (previously copied)
- 2 - Choose the right Com port (if not done yet)
- 3 - Enable the display
- 4 - Click Apply

![](https://i.imgur.com/Zse9rxU.png)
You're set-up !