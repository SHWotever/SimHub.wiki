# Yellow flag example 

Enabled formula : `[DataCorePlugin.GameData.NewData.Flag_Yellow]`

![](https://i.imgur.com/QAEfDe8.png)

# ETS 2 Blinker

Enabled formula : `[DataCorePlugin.GameRawData.Lights.BlinkerLeftOn]`

![](https://i.imgur.com/ZemY401.png)

# Low fuel alert

## Blink a led when fuel remaining laps is under two laps

Enabled formula : `[DataCorePlugin.Computed.Fuel_RemainingLaps]> 0 && [DataCorePlugin.Computed.Fuel_RemainingLaps]< 2`

![](https://i.imgur.com/VnZr40V.png)

## Blink a led when fuel remaining liters is under a value

Enabled formula : `[DataCorePlugin.GameData.NewData.Fuel] < 20 && [DataCorePlugin.GameData.NewData.Fuel] > 0`

![](https://i.imgur.com/ZmYUDzv.png)



