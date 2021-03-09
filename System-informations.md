# Introduction

Simhub can collect system informations (CPU temperatures ...) coming from various utilities. 

# System information configuration

In settings go to "System Infos", enable the wanted providers (1) then choose for each major metrics which provider and data must be used (2)

![](https://i.imgur.com/78qTni2.png)

**NB : Currently only afterburner and HWinfo can provide game frame rate. For both utilities, you must have RTSS running to t get the information.**

# Using System data in displays

All the "aggregated" data are exposed as `SystemInfosProvider`

![](https://i.imgur.com/RRCB1Gt.png)

# Available prodiders

## OpenHardwareMonitor

OpenHardwareMonitor runs directly inside simhub. In order to collect properly data you need to run Simhub as administrator

## Aida64

### Aida64 installation

https://www.aida64.com/downloads

### Aida64 configuration

![](https://i.imgur.com/O8c3Gur.png)


## HWINFO

**Starting from HWINFO 7.0 Shared memory is only available in the paid "pro version" (Free will be disabled after 12hours : https://www.hwinfo.com/forum/threads/important-changes-to-hwinfo64-coming-soon.7092/)**

### Configuration
- Go in settings

![](https://i.imgur.com/EkgYdfZ.png)

. Go in General and enable Shared memory support : 

![](https://i.imgur.com/bBgZsyD.png)

## Afterburner

The `Afterburner provider` allows you to read various system data from afterburner, including GPU infos (temperatures) or framerate.

### Afterburner installation

https://www.msi.com/page/afterburner

### Afterburner configuration

In afterburner make sure to check framerate, then you can check any other metrics you want to see available in SimHub : 

**If simhub does not shows Afterburner as connected you probably have too many active monitoring, in this case make sure to uncheck some of them in afterburner settings and restart both simhub and afterburner.**

![](https://i.imgur.com/Wzzn18x.png)
