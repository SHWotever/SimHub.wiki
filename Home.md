# ACHub Manual

## Concepts

### Events

Events can be used to trigger some actions, for exemple when you enter in pits you can display a specific screen.

#### Available events
* DataCorePlugin.NewLap : When you pass finish line
* DataCorePlugin.SessionRestarted : When you restart session
* DataCorePlugin.SessionStatusChanged : When game status is changed (pause/live/replay ...)
* DataCorePlugin.GameStarted : Game has been started
* DataCorePlugin.GameStopped : Game has been stopped
* DataCorePlugin.GameVolumeChanged : Game volume has been changed
* DataCorePlugin.PitEnter : You have entered in pits
* DataCorePlugin.PitOut : You left the pits
* PersistantTrackerPlugin.NewAllTimeBest : A new best has been recorded for this car/track
* PersistantTrackerPlugin.NewRecord : A new time has been recorded
* SerialDashPlugin.RPMStartOffsetChanged : You have changed the RPM start offset
* SerialDashPlugin.BlinkTriggerRatioChanged : You have changed the RPM blinking value
* SerialDashPlugin.LowFuelLapLevelChanged : You have changed the Low fuel alert level
* SerialDashPlugin.LowFuelLapAlert : Low fuel alert 
* SerialDashPlugin.DisplayIntensityChanged : You have changed the display intensity

