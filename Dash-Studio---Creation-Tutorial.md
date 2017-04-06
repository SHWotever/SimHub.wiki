# Create a New Dash

In the Dash Studio plugin main list - Click on `New dashboard' then type the name and then click on EDIT:

![](DashStudio_NewDash.gif)


## Chapter 1 - A Real driver doesn't need a bloated dash!

> A real driver doesn't need a bloated dash - Gear, Speed and RPM will do the trick!

### Add the gear indicator

![](DashStudio_GS_1.gif)


Hmm...too basic - we should make it more glorious! 
- Change font family and font size in property grid

![](DashStudio_GS_2.gif)


### Make it a bit more curvy

Add a ellipse then move it to the background, set colors and size.

![](DashStudio_GS_3.gif)


### A dash without RPM and Speed should not be named a dash

I guess we should fix this
![](DashStudio_GS_4.gif) 


### Fifty Shades of Gradient

![](DashStudio_GS_5.gif)


### It's over ... 

What ?? You want more ? Ok, ok ... let's add a RPM bar.

![](DashStudio_GS_6.gif)

Progress bar is a "basic" component meaning that by default it's not bound to game data. In order to make it display the current RPMs, we use `property binding` (FX), in order to set the `value` property of the progress bar to the ingame current RPM. The syntax used is the ncalc syntax. In this example we just use the current RPM percent as-is.  
  