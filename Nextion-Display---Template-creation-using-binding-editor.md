# Introduction

Since 6.5.0 Simhub offers an editor to edit nextion mappings.

# Template creation process overview

The process of creating a template works as follows :

- Create the nextion template using the nextion editor, this will act as a "skeleton" containing pages, fonts, texts slots - When this template is done it's uploaded to the nextion.
- Configure simhub to use the new template
- Create the "mapping" in SimHub, the mapping will allow to give life to your nextion template, define roles for your pages, set text for each pages, trigger a page when an event occurs ...

# Detailled process 

## Template creation in nextion editor 

### Open the editor

Simhub uses a custom version of the nextion editor bundled with it. In your start menu you will find it under the name "Simhub nextion editor" 

![](https://i.imgur.com/XcVf25A.png)

### Create a new template 
Create a new template and save it inside simhub nextion templates folder (usually `C:\Program Files (x86)\SimHub\NextionTemplate`)

![](https://i.imgur.com/GyPwGmH.gif)

### Configure the template to talk correcty with SimHub

**This step is critical for simhub to work correctly make sure not to forget it when you will add another page !**

#### In all pages "preinitialize" event put :
```
baud=115200
sendme
```

![](https://i.imgur.com/xH4FBmS.gif)

### Create your skeleton (Nextion template)
**I won't cover in details the editor usage since it only relies on the itead editor manipulation, you can refer to the manufacturer documentation**
https://nextion.itead.cc/editor_guide/

Create your skeleton by putting all the texts/progressbars/Images required. it will act as a skeleton, 
A few advice to make your life easier :
- Dont use too much pictures, fonts, and avoid leaving unused pictures in your template, it will slow down upload. 
- Uses clean default text and values in your template.
- Give proper names to your texts and component names. 
- **Keep consistant in your component names !** If on multiple pages you have a text showing speed for instance, always give it the same name, so you will be able to map all of them in one shot later.
- Only use lower cases component names !
- You can create a "idle page", ideally it should be the first one, so if Simhub is not running if will show anyway.

You can find a little step by step video (click to view) :  
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/0zFuGD6DXZ8/0.jpg)](https://www.youtube.com/watch?v=0zFuGD6DXZ8)

### Upload the template to the nextion

**If you use an arduino micro as a bridge please see dedicated iunstructions here : https://github.com/zegreatclan/AssettoCorsaTools/wiki/Nextion-Display#wiring-nextion-through-an-arduino-micro**

**Before uploading always close simhub to avoid any conflicts !**

![](https://i.imgur.com/d2jvNL6.gif)

### Generate the SimHub structure file.

Before going to simhub, make sure to generate the structure file, and after any changes to your nextion template : 
![](https://i.imgur.com/erI8AOH.png)

### Configure SimHub 

In simhub choose your template, your nextion serial port,check use editor, set is as enabled and hit `apply` : 
>If the template does not appears make sure you have saved your nextion template inside the correct folder 
![](https://i.imgur.com/C4LxRQ6.gif)

