# ACHub Manual

## Concepts

### Events

Events can be used to trigger some actions, for instance when you enter in pits you can display a specific screen.

#### Available events
* `DataCorePlugin.NewLap`
   * When you pass finish line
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
