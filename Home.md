# ACHub Manual

## Updating software

* To keep your settings, please backup or do not overwrite your "plugindata" folder
* Arduino skeches are almost never updated, it will be explicitly specified if they are updated

## Data

### Concepts

When AC is connected data are regularly updated, data are available for custom expressions, or output plugins,
By convention *.NewData.* are up to date data, *.olddata.* are previous data.

*.Graphics.*, *.Physics.*, *.StaticInfo.* are RAW game data.

## Events

Events can be used to trigger some actions, for instance when you enter in pits you can display a specific screen.

### Available events
* `DataCorePlugin.NewLap`
   * When you pass finish line
* `DataCorePlugin.NewValidLap`
   * When you pass finish line and AC records a lap time
* `DataCorePlugin.SessionRestarted` 
   * When you restart session
* `DataCorePlugin.SessionStatusChanged` 
   * When game status is changed (pause/live/replay ...)
* `DataCorePlugin.GameStarted` 
   * Game has been started
* `DataCorePlugin.GameStopped` 
   * Game has been stopped
* `DataCorePlugin.GameVolumeChanged` 
   * Game volume has been changed
* `DataCorePlugin.PitEnter` 
   * You have entered in pits
* `DataCorePlugin.PitOut` 
   * You left the pits
* `PersistantTrackerPlugin.NewAllTimeBest` 
   * A new best has been recorded for this car/track
* `PersistantTrackerPlugin.NewRecord` 
   * A new time has been recorded
* `SerialDashPlugin.RPMStartOffsetChanged` 
   * You have changed the RPM start offset
* `SerialDashPlugin.BlinkTriggerRatioChanged` 
   * You have changed the RPM blinking value
* `SerialDashPlugin.LowFuelLapLevelChanged` 
   * You have changed the Low fuel alert level
* `SerialDashPlugin.LowFuelLapAlert` 
   * Low fuel alert 
* `SerialDashPlugin.DisplayIntensityChanged` 
   * You have changed the display intensity

### Inputs

Inputs gives you access to your wheel buttons and to the TM1638 modules buttons, you can bind a button of your joystick to an action, for instance you can bind a button of your joystick to change current screen. 

#### Available inputs

* TM1638 buttons
* Joysticks (wheel buttons), buttons and POV

### Actions

Actions can be triggered by inputs or events you can control lot of ingame stuffs.

#### Available actions

* `DataCorePlugin.StartReplay` 
   * Start in game Replay
* `DataCorePlugin.StartSlowMotion` 
   * Start in game Slow Mo
* `DataCorePlugin.SwitchABS` 
   * Switch in game ABS
* `DataCorePlugin.SwitchTractionControl` 
   * Switch in game traction control
* `DataCorePlugin.SwitchInGameApps` 
   * Switch in game apps visibility
* `DataCorePlugin.RestartSession` :
   * Restart in game session (ctrl + o)
* `DataCorePlugin.SwitchPlayersNames` 
   * Not implemented
* `DataCorePlugin.SwitchAutomaticGearbox` 
   * Switch in game automatic gear box 
* `DataCorePlugin.SwitchRacingLine` 
   * Switch in game optimal racing line
* `DataCorePlugin.SwitchDamageDisplayer` 
   * Switch in game dame display
* `DataCorePlugin.IncrementGameVolume`
   * Game volume + (using windows mixer, wont affect other software, or system volume) 
* `DataCorePlugin.DecrementGameVolume`
   * Game volume - (using windows mixer, wont affect other software, or system volume) 
* `DataCorePlugin.IncrementSystemVolume` 
   * System volume + 
* `DataCorePlugin.DecrementSystemVolume` 
   * System volume - 
* `ShellPlugin.xxxxx` 
   * Start any script of name `xxxxx` stored in folder `ACHub folder\ShellMacros`
* `SerialDashPlugin.IncrementRPMStartOffset` 
   * + 2% to low RPM range (leds)
* `SerialDashPlugin.DecrementRPMStartOffset` 
   * - 2% to low RPM range (leds)
* `SerialDashPlugin.IncrementLowFuelLapLevel` 
   * + 2% to remaining fuel laps alert
* `SerialDashPlugin.DecrementLowFuelLapLevel` 
   * - 2% to remaining fuel laps alert
* `SerialDashPlugin.IncrementDisplayIntensity` 
* `SerialDashPlugin.DecrementDisplayIntensity`
* `SerialDashPlugin.IncrementBlinkTriggerRatio` 
   * +2% to High RPM level (led blinking)
* `SerialDashPlugin.DecrementBlinkTriggerRatio` 
   * -2% to High RPM level (led blinking)
* `SerialDashPlugin.NextScreen` 
   * Switch to next screen
* `SerialDashPlugin.PreviousScreen` 
   * Switch to previous screen
* `SerialDashPlugin.DisplayScreen_xxx` 
   * Display specific screen until you use next or previous screen
* `SerialDashPlugin.DisplayScreenFor1s_xxx` 
   * Display specific screen for 1 second and come back to previous screen
* `SerialDashPlugin.DisplayScreenFor3s_xxx` 
   * Display specific screen for 3 seconds and come back to previous screen
* `SerialDashPlugin.GoToFirstScreen` 
   * Go back to first screen of current mode (IDLE or running)

## Screens
![](http://i1072.photobucket.com/albums/w363/nguilb/ScreenHunter_06%20May.%2022%2013.50_zpsamudsjog.jpg)

### Hardware
If you reverse (upside down) a screen simply check "Reverse module X", text and leds will be flipped.
Detected modules gives you the count of modules reported by hardware.

### Screens generalities
Screens are splitted in 3 kinds of screens : 

* `ACRUNNING` : They are available while AC is running, they will show using previous or next actions, first `ACRUNNING` screen is automatically used when ac is running
* `ACIDLE` : They are available while AC is _not_ running, they will show using previous or next actions, first `` `ACIDLE` screen is automatically used when ac is running
* Others : others are only accessibles using input mapping or action mapping, you can for instance create a specific screen only shown on new lap.

### Settings 

![](http://i1072.photobucket.com/albums/w363/nguilb/ScreenHunter_10%20May.%2022%2014.33_zpsvsbqdhrn.jpg)
* RPM Start : 
   * Define RPM LED starting value, if you set to 20% and MAXRPM is 10000, RPM Leds will start at 2000 RPM
* RPM BLINK : 
   * Define RPM Blinking starting value, if you set to 90% and MAXRPM is 10000, RPM Leds will start blinking at 9000 RPM
* Low fuel alert level
   * Set minimum laps remaining with current fuel before the LowFuelAlert event will be thrown, makes also blink Fuel leds blink
* Repeat low fuel alert
  * When on low fuel LowFuelAlert will be repeated at speficied interval

### Create a new screen

Click "new" on screen list to add a new screen
![](http://i1072.photobucket.com/albums/w363/nguilb/ScreenHunter_08%20May.%2022%2014.00_zpsqrbsbhrx.jpg)

* Screen name : please give an unique screen name (a-Z and 1-9 characters are allowed)
* Include this screen when AC is running : set this screen as `ACRUNNING`
* Include this screen when AC is not running : set this screen as `ACIDLE`
* Blink interval : if > 0, the screen will blink (on/off) at the given interval in milliseconds
* Screen 1/2/3/4 : define each module text. If no parts are defined 1'st screen of current mode (IDLE/RUNNING) will be used.

### Define one module text 

Each module is composed of one or more parts, there are two kind of parts:
* Text : Simply type a text
* Expression : Used to insert live data, almost all 
   * Max part length : will give this expression a fixed length for instance 3 chars, dots doesn't count as a full character.
   * Right to left : used in combination of Max part length, will right align expression result
   * Custom format : How to format part, some examples :
       * "0.00" will format a value like `1.2468` to `1.25`
       * "0" will format a value like `1.2468` to `1`

For instance creating a simple `[Lap  ] [GEAR] [  SPEED]` will require to add 3 expressions :

![](http://i1072.photobucket.com/albums/w363/nguilb/ScreenHunter_09%20May.%2022%2014.24_zpsux4st9vt.jpg)

* Expression 1 : `DataCorePlugin.GameData.NewData.Graphics.CompletedLaps`
   * Fixed Length": 3
   * Format String": "0"
   * Right Align": false
* Expression 2 : `DataCorePlugin.GameData.NewData.Gear`
   * Fixed Length": 1
   * Format String": "0"
   * Right Align": false
* Expression 3 : `DataCorePlugin.GameData.NewData.Physics.SpeedKmh`
   * Fixed Length": 4
   * Format String": "0"
   * Right Align": true

# Scripting

## Script file

Create a new `ini` file in  `NCalcScripts` folder it will automatically loaded at ACHub startup

## Script structure and execution

Script is a ini like file, each section represents an instruction

Exemple of variable déclaration
```ini
[Variable]
name='currentgear'
value=[DataCorePlugin.GameData.NewData.Gear]
```
Each value after the `=` is an NCalc expression (https://ncalc.codeplex.com/)

Script is executed just before displaying screens and so can access to all the values available

### Ncalc reference

### Instructions reference

#### Creating variable : [Variable]

Description :
Creates a new script variable which will available later in the script

Exemple : 
```ini
[Variable]
name='currentgear'
value=[DataCorePlugin.GameData.NewData.Gear]
```
Syntax :
* name : name of variable to create, they will be after available with `context.` prefix
* value : value of the variable



