## Draw.translate(x, y)
`Draw.translate()` simply translates everything x pixels to the left and y pixels down.
## Draw.rotate(t)
`Draw.rotate()` rotates everything about (0, 0), by an angle of t radians. Since the point (0, 0) can be moved with `Draw.translate()`, they are often used together.
## Draw.scale(xScale, yScale)
`Draw.scale()` scales the canvas, dilating it horizontally by a factor of xScale, and vertically by a factor of yScale. xScale defaults to 1, and yScale defaults to xScale.
## Draw.skew(xSkew, ySkew)
`Draw.skew()` is a transformation that slants everything. A good way to visualize it is `Draw.translate()` changes the x-and-y-intercepts of the axes, Draw.skew() changes their slope.
## Draw.pushMatrix() & Draw.popMatrix()
`Draw.pushMatrix()` stores the current matrix state on the stack, `Draw.popMatrix()` replaces the current state with the top of the stack. A good way to think of a stack is a more simple array. Every time `Draw.pushMatrix()` is used, it puts the transformation state on the top of the stack. When `Draw.popMatrix()` is used, it takes the topmost item off of the stack, and replaces the current transformation state with that.
## Related Pages
* [Shape Basics](https://github.com/TemporalFuzz/KAPhy/wiki/Shape-Basics)
* [Color Basics](https://github.com/TemporalFuzz/KAPhy/wiki/Color-Basics)
* [Animation Basics](https://github.com/TemporalFuzz/KAPhy/wiki/Animation-Basics)