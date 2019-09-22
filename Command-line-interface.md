When SimHub **is already running** it's possible to control Simhub from command line
(Feature available from Simhub 6.8.7)
# Actions

## Minimize main window
```
"C:\Program Files (x86)\SimHub\SimHubWPF.exe" -minimize
```

## Restore main window
```
"C:\Program Files (x86)\SimHub\SimHubWPF.exe" -restore
```

## Exit simhub
```
"C:\Program Files (x86)\SimHub\SimHubWPF.exe" -exit
```
## Swith current game
Changes the active game :
```
"C:\Program Files (x86)\SimHub\SimHubWPF.exe" -switchgame GameCode
```
Examples :
```
"C:\Program Files (x86)\SimHub\SimHubWPF.exe" -switchgame AssettoCorsa
"C:\Program Files (x86)\SimHub\SimHubWPF.exe" -switchgame rfactor2
```

## Trigger Action
Triggers a simhub action by it's name :
```
"C:\Program Files (x86)\SimHub\SimHubWPF.exe" -triggeraction ActionName

```
Example :
```
"C:\Program Files (x86)\SimHub\SimHubWPF.exe" -triggeraction ShakeITBSV3Plugin.MainFeedbackLevelIncrement
```

