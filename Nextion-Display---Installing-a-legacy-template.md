**Legacy templates are now deprecated, please refer to the following article to migrate to the new editor : [Migrating legacy templates to editor templates](https://github.com/zegreatclan/SimHub/wiki/Nextion-Display---Migrating-legacy-templates-to-editor-templates)**

# Upload the design

**Before uploading make sure SimHub is closed !**

## Open SimHub nextion editor 

![](https://i.imgur.com/F3Hhvt3.png)

## Open the design you want to upload

![](https://i.imgur.com/0dzoODI.png)

For the demo we will use one template of the BuToNz package (available in C:\Program Files (x86)\SimHub\NextionTemplate\BuToNz - Nextion Template Pack v1\4.3\599XX)

## Upload the design 

**[If you use an arduino nano instead of a TTL please refer to the specific upload instructions](https://github.com/zegreatclan/SimHub/wiki/Nextion-Display#uploading-nextion-template-through-arduino-micro)**

![](https://i.imgur.com/oyHj3K3.png)

Choose the com port if you know it and click "go" :

![](https://i.imgur.com/oIgQ1fh.png)

The design will now upload.

![](https://i.imgur.com/MMb6VfQ.png)

## Configure SimHub

### Copy the required files 

Coming with the template you will find two additional files (`.hmistruct` and `.ini`) :

![](https://i.imgur.com/shm43PX.png)

Copy these files into `C:\Program Files (x86)\SimHub\NextionTemplate` 

![](https://i.imgur.com/8xse0Hs.png)

### Configure SimHub 

Restart simhub if it was running to take the new files into account
Then in nextion settings :
![](https://i.imgur.com/gbwF27T.png)
- 1 - Choose the right Com port (if not done yet)
- 2 - Choose the template file (previously copied)
- 3 - Unckeck use editor
- 4 - Choose the correct mapping file (previously copied)
- 5 - Check "enabled"
- 6 - Click Apply

You should see the number of FPS goes from 0 to a value : 

![](https://i.imgur.com/9r7RwOn.png)

You're set-up !

