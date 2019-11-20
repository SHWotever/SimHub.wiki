# Introduction

The led editor allows you to create simple or complex led layouts.

## Editor Overview

![](https://i.imgur.com/ucNy3uY.png)

1. Allows to manage and change active profile. A profile contains an entier led definition. The editor will remember the last profile used for the current game and reload it after a game change.
2. Allows to edit the profile : title, game ...
3. Open the test-data editor : most of the game data can be simulated using the test data editor.
4. LED Brightness control
5. Result preview : shows the overall result of the led profile using the current game data or test data (using test data editor)
6. Add a new effect from the effects library.
7. Add a simple group to the profile

## Test data editor

The test data editor allows you to simulate most game data in order to test your layout. To use it 
- Click on "open test data editor".
- The test data editor will open and will be enabled by default, you can disable it anytime to use live data by unchecking the following checkbox, or simply close the window :

    ![](https://i.imgur.com/QJxbSRJ.png)
- Then you can change the current status, game running or not running, rpms ... and see the effect on the led preview.
![](https://i.imgur.com/I8Lx6OD.gif)

## Concepts

There are two main categories of effects : effects groups and effects

### Groups

Allows you to put multiple effects inside a group, the group can be simply for the organization (group all flags led together for instance) or a group can apply an effect to all the child effects, like scrolling, blinking or enabling the child effects under some conditions (when the game is running, for a specific car model ...).

A simple effect group :
![](https://i.imgur.com/lrVGABv.png)

A conditionnal group which will activate only when the game is running :

![](https://i.imgur.com/CcA2NqS.png)
### Effects





