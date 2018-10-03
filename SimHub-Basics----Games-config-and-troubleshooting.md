# Where to download 

You can download latest version of SimHub Here : http://www.racedepartment.com/downloads/simhub-diy-sim-racing-dash.10252/

# Configure games

When a game requires configuration you will find instructions directly accessible from SimHub : 
> Note : This message only appears to show instructions for the current game, It does not indicates if the game has been correctly configured or not

![](https://i.imgur.com/wy7wzSC.png)

# Automatic game configuration

If the game has been detected as installed and SimHub has the ability to configure the game for you you will see the following message allowing to install the plugin or configure the game : 

![](https://i.imgur.com/rUTl2hc.png)

# Check if Simhub is connecting

After entering in a race Switch to SimHub you will see in the title "Game connected" (Most of the games Simhub will show as deconnected when you are in the menus)

![](https://i.imgur.com/uwwcPMF.png)

# Games troubleshooting

If somehow the game connection does not works here a review list :

- Does your game is legal ? If not it's probably why SimHub won't work. Steam shop is a good way to solve this ...
- Try to reboot your computer
- Your antivirus/firewall is not your friend in this situation, try to disable it and restart both Simhub and the game to check if it is causing troubles. (Some antiviruses blocks codemasters telemetry for instance)
- Try to run SimHub as administrator. Steam randomly starts games as administrator which will prevent simhub from detecting the game. You can configure SimHub to run as administrator in the Settings to avoid connectivity problems.
![](https://i.imgur.com/J3jwWGb.png)
- Most games will be only recognized when you enter in a race (AC, Codemasters ...)


## Game specific troubleshooting

### Assetto corsa

- Some mods may mess up AC shared memory, please try first official AC tracks and cars
- Some Alternate launchers such as Content Manager, runs AC as administrator, please run SimHub as administrator in this case
- Opponents are missing on map and in the leaderboard : Make sure you have enabled the CrewChief plugin inside AC options : https://www.youtube.com/watch?v=RL9F9cq5qYk&t=3s


### Codemasters Games

- Some other dash/telemetry tools modifies the games config files to suit their own needs. In this case you need to configure a dedicated UDP channel for SimHub in addition of these tools. If required you can change SimHub Codemasters UDP port in the simhub settings :

![](https://i.imgur.com/z6YciV8.png)

#### Samples config 

The config files can be found in : `{Documents}\MyGames\{GameName}\hardwaresettings\hardware_settings_config.xml`

Exemple : `C:\Users\wotever\Documents\My Games\F1 2017\hardwaresettings\hardware_settings_config.xml`

- Dirt 4

![](https://i.imgur.com/B9DowSF.png)

- Dirt Rally

![](https://i.imgur.com/bWSOAys.png)

- F1 2015

![](https://i.imgur.com/rYvX2v9.png)

- F1 2016

![](https://i.imgur.com/KPiivad.png)

- Grid Autoport

![](https://i.imgur.com/eRxwcLN.png)

### Project CARS 

- Project cars UDP channel can't be shared, SimHub mainly uses UDP for leaderboard and some advanced game info.

### RFactor 2

- If you have some problems with opponnents data displaying instead of you own data (Dash displaying speed from opponent for instance) makes sure that you are running to the latest plugin version coming from SimHub.
- Make sure you have removed old telemetry plugin (in doubt remove all and reinstall the latest plugin from simhub)

### Dirt 3 

- Telemetry only works natively on DIRT 3 GFWL edition

Dirt 3 Complete Edition telemetry is broken and may crash at the beginning or the end of the race :
Thanks to RoccoC a fix is available here : 
Fix page : https://github.com/RoccoC/DiRTTelemetryErrorFix
download link : https://github.com/RoccoC/DiRTTelemetryErrorFix/raw/master/bin/DiRTTelemetryErrorFix_Release.zip

### ETS2 / ATS

- Make sure you have a SDK warning at ATS/ETS2 startup
- Install C++ redistrubuable for VS2012 x64 : https://download.microsoft.com/download/D/3/B/D3B72629-7D95-49ED-A4EC-7FF105754124/VSU4/vcredist_x64.exe
- Some other telemetry apps use a fork of the original telemetry plugin, sadly they are not compatible with the one used with Simhub, please remove them to make SimHub works.
- Avoid using beta versions as they are not all compatible with the plugin.