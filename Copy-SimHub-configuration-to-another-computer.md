# How to copy all your SimHub settings to another computer.

The easiest way is the following : 

- Backup your whole Simhub folder `C:\Program Files (x86)\SimHub\`
- Copy it at the same location on the new computer
- Delete `C:\Program Files (x86)\SimHub\Packages\PackagesInstalled.json` on the new computer, so all the drivers and dependencies gets installed on your new computer.
- Install the latest SimHub version on `C:\Program Files (x86)\SimHub\`

All your settings, dashes etc ... will be recovered 

**Limitations :**

- On a new computer, your controllers will be recognized as new devices and new names will be given, you can reduce the impact by deleting the following file : `C:\Program Files (x86)\SimHub\PluginsData\Common\JoystickNames.json`
- ShakeIt sound card settings will be lost (not the effects profiles), make sure to export them from the old computer and reimport them on the new one.
- The global settings (license ... units ...) won't be copied. But it's only a very small part of the settings easy to reconfigure. 
- **To apply again the licence simply reuse the licence file which you originally received by mail (it was recommended to save it, for safety reasons we do not provide copies of the licence file once activated).**