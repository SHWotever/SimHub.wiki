# Dual Colour Model
![](https://i.imgur.com/MF6fOVM.png)

This model is the most easy to use, and can be daisy chained in a few seconds using the ribbon cable :

In order to use an extra module, you simply need to add an additional strobe (stb wire connected from arduino to the first module).

This schematic covers the wiring of two modules, to connect only one you don't need the stb1 wire (dashed orange)

**Warning : Be really cautious if you try to un-solder the connector, it looks like the board is double sided and requires _perfect_ soldering to replace it with simple wires. Removing the connector may lead to non working module or display errors (due to improper connection)**

![](https://i.imgur.com/6MS88S4.png)



# Single Colour Model
This model is the most widely found on ebay and such shops, it's smaller than the original version and only supports one led colour.

**When using this model, you must edit the default tm1638 led mappings settings to show only green color (yes green !)**

![](https://i.imgur.com/sfDWgXg.png)

## One module wiring

![](https://i.imgur.com/KhGHVql.png)

## Two modules wiring

![](https://i.imgur.com/TtTpH8o.jpg)


## LED Configuration for single color TM1638

Edit the default layout :

![](https://i.imgur.com/LzI2hH4.png)

Replace red with green in the second mapping :
![](https://i.imgur.com/oZOBjd0.png)