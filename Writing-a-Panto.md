# PantoDraw
Every PantoDraw pantograph is going to have two sections:

`propagate:` and `design:`

Below each one is going to be a list of commands that define the single design that gets repeated, and the settings for how to repeat it across a quilt.

## Propagate
These settings are all optional, but if you want to change the size of the quilt that the screen represents, `scale` should always be the first thing that you type under "propagate:".
> `scale <Number>`

The default is going to be 1 ft x 1 ft, so the number that you enter after `scale` will change this to a new size. Remember, the design number are in _inches_ and this is in _feet_. It currently can only scale up in a square. So `scale 2` will create a 2 x 2 ft proxy quilt, but `scale 3 4` will throw an error.

> `spacing <Number>`

This option specifies how many _inches_ apart vertically the design is on the quilt. AKA, how many inches would the sewing machine move upwards from the beginning of the design to start moving horizontally again. 

> `curve <Low or High>`

This option will take a design and curve the edges rather than have a sharp corner. "Low" will only curve the corners a little bit, while "High" will make the design like loops.

## Design
This is where you can define the actual single line design that gets propagated across the quilt, horizontally and vertically. There are two commands, with arguments given in inches. The design will always start in the middle of the screen, facing direction left. You can think about it like a turtle has a pen taped to them, so you tell the turtle how far to walk or how much to turn, and then it draws a line behind it as it follows your instructions.
> `draw <Number>` 

Draws a line in the direction the "turtle" is facing, the number of _inches_ specified by the argument. If you draw a line first thing, it will draw directly left.

> `turn <left or right> <Number>`

Turns the "turtle" to the left or right by the specified number of degrees. 90 will give you a right turn, 180 will turn the turtle completely around.
