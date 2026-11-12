There are a couple of modules used for Aqua OS. These are basic and easy to understand by looking at them, but in case you aren't fluent in C, we have you covered.

## Draw Module
Used for drawing things on the screen.

###  `draw.DrawPixel(x, y, colorindex)`

* `x`: the x position of the drawn pixel
* `y`: the y position of the drawn level
* `colorindex`: color index of 1-9 for all the colors I added 

## Print Module

### `writeLine(sentence, color)`

* `sentence`: The string you want to print
* `color`: the color you want to print expressed as a bit like `0x0F`