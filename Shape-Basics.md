# Shape Basics
KAPhy has a lot of drawing commands, designed to mimic those of KA's typical PJS environment. All of them are methods of the `Draw` object.
## Draw.background(fill)
Sets everything to the given color, overwriting everything you've drawn. Can be used in any of six ways:
* `Draw.background()` - Color defaults to white
* `Draw.background(brightness)` - Gray, and `brightness` determines how light it is.
* `Draw.background(colorObject)` - Uses a colorObject as the new background color.
* `Draw.background(brightness, alpha)` - Gray, with `alpha` determining transparency.
* `Draw.background(r, g, b)` - Typical RGB usage.
* `Draw.background(r, g, b, a)` - Typical RGBA usage.
## Draw.rect(x, y, w, h, *tl, *tr, *br, *bl)
`Draw.rect` simply draws a rectangle on the canvas. In the default rect mode, (x, y) is the rectangle's top left corner, w is width, and h is height. The latter four parameters are corner roundness. If `tl` is specified, all unspecified corner roundness arguments default to `tl`. Otherwise, they all default to zero.
## Draw.ellipse(x, y, w, h)
`Draw.ellipse` draws an ellipse. In the default ellipse mode, (x, y) is the center, w is the horizontal diameter, and h is the vertical diameter.
## Draw.arc(x, y, w, h, start, stop)
`Draw.arc` draws an arc, in a cake/pie slice style. The first four parameters are the same as ellipse, and the others specify the start/stop angles of the "slice".
## Draw.ellipseSection(x, y, w, h, start, stop)
`Draw.ellipseSection()`, while similar to `Draw.arc()`, draws the section differently. Rather than a pie slice, it draws it more like the shape of a filled-in opening-parenthese (.
## Draw.line(x1, y1, x2, y2)
`Draw.line()` draws a stroke-only line from one endpoint to the other.
## Draw.poly(x1, y1, x2, y2, ...)
`Draw.poly()` draws a polygon with each vertex specified by the arguments. For example, (x1, y1) is a vertex, as is (x2, y2)
## Draw.text(content, x, y)
`Draw.text()` renders a given string of text at a given x and y. In the default text modes, y is the bottom of the first line and x is the left of the string.

Note: "\n" support has not yet been added, though it will likely be supported in the next update.
## Path Commands
### Draw.beginShape()
Initiate a path, putting the renderer in "Shape Mode". While in shape mode, non-path shape commands, color commands, and transform commands *cannot be used*.
### Draw.endShape()
End the current path, disabling Shape Mode and rendering the shape that the path defined.
### Draw.vertex(x, y)
Add a normal vertex to the path.
### Draw.quadVertex(cx, cy, x, y)
Add a quadratic-ly curved vertex, with a single control point.
### Draw.bezierVertex(cx1, cy1, cx2, cy2, x, y)
Add a cubic bezier vertex, with two control points instead of one.
## Related Pages
* [Color Basics](https://github.com/TemporalFuzz/KAPhy/wiki/Color-Basics)
* [Image Basics](https://github.com/TemporalFuzz/KAPhy/wiki/Image-Basics)