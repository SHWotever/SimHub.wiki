# Introduction

Nextion template is made of three parts :

- `Nextion template` (`.hmi` file) which is made with Nextion editor and uploaded to Nextion display
- `Nextion structure`  (`.hmistruct` file) which describe Nextion display components and used by SimHub
- `Mapping file`  (`.ini` file) which is a "mapping" file to describe how SimHub must use the nextion display

# Custom Nextion Editor

SimHub is bundled with a custom nextion editor, which can be found in `SimHubNextionEditor` folder inside archive


# Update Nextion Structure File

**After each nextion diusplay modification you have to update Nextion structure file.**

In nextion editor click on `Create mapping file` in main toolbar

![](PastedPicture-2016-04-22-08-31-13.jpg)

Structure file will be created alongside `HMI` file

![](PastedPicture-2016-04-22-08-32-35.jpg)

# Add a new page
## In nextion editor

All pages must have in `Preinitialize event` the `sendme` instruction

![](PastedPicture-2016-04-22-08-36-36.jpg)


## In mapping file

### Hide page
Add to the `skippedpages` section the page

Syntax :

```ini
; Ignore these pages from SimHub rotation
[skippedpages]
{pagename}=skip
```

Exemple
```ini
; Ignore these pages from SimHub rotation
[skippedpages]
printer=skip
system=skip 
virtmessage=skip
```


Exemple :

### Create virtual pages using this page
Add to the page `virtualpages` section


```ini
[virtualpages]
gamevolumechanged=virtmessage
rpmalerttriggerchanged=virtmessage
sessionstarted=virtmessage
newlap=virtmessage
```


