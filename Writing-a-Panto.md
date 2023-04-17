# Pantograph
Every panto is going to have two sections:

`propagate:` and `design:`

Below each one is going to be a list of commands that define the single design that gets repeated, and the settings for how to repeat it across a quilt.

## Propagate
These settings are all optional, but if you want to change the size of the quilt that the screen represents, `scale` should always be the first thing that you type under "propagate:".
> `scale <Number>` or `scale <Number> <Number>`

The default is going to be 1 ft x 1 ft, so the number that you enter after `scale` will change this to a new size. Remember, the design number are in _inches_ and this is in _feet_. One number will keep it as a square, or you can enter two numbers to specify width x height. So `scale 3 4` will create a design for a quilt sized 3 ft x 4 ft. 

> `spacing <Number>`

This option specifies how many _inches_ apart vertically the design is on the quilt. AKA, how many inches would the sewing machine move upwards from the beginning of the design to start moving horizontally again. 

> `curve <Percent>`

This option will take a design and curve the edges rather than have a sharp corner. This is specified as a number between 0-100 that is a percent on how "curvy" it is. 100 is the most curvy (think loops) and smaller numbers mostly round the corners.

## Design
This is where you can define the actual single line design that gets propagated across the quilt, horizontally and vertically. There are two commands, with arguments given in inches. The design will always start in the middle of the screen, facing direction left. You can think about it like a turtle has a pen taped to them, so you tell the turtle how far to walk or how much to turn, and then it draws a line behind it as it follows your instructions.
> `draw <Number>` 

Draws a line in the direction the "turtle" is facing, the number of _inches_ specified by the argument. If you draw a line first thing, it will draw directly left.

> `turn <left or right> <Number>`

Turns the "turtle" to the left or right by the specified number of degrees. 90 will give you a right turn, 180 will turn the turtle completely around.
