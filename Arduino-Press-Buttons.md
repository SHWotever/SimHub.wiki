# Read before 

**Only arduino pro micro have Gamepad native support, if you want to get it recognized as a controller within the game, make sure to use arduino pro micro. Otherwise only SimHub will see inputs**

# Supported buttons

Any momentary switch will do the trick.

# Wiring 

**On nano avoid A6, A7 as they don't have digital capability. And D13 due to arduino on board led**
![](https://i.imgur.com/p0PKo0l.png)
## Configuration

Set how many buttons are wired and pins used then upload the sketch

![](https://i.imgur.com/DmUlqRY.png)
# Gamepad/Controller mode (Arduino pro micro or ATMega32U based boards)
![](https://i.imgur.com/I9DkW3z.png)

## Usage 

Buttons can be used in simhub for any arduino board, or be seen as Gamepad for arduino micro (when enabling the option)