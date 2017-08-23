# Shape Basics
KAPhy has a lot of drawing commands, designed to mimic those of KA's typical PJS environment. All of them are methods of the `KAPhy.Draw` object.
## KAPhy.Draw.background(fill)
Sets everything to the given color, overwriting everything you've drawn. Can be used in any of six ways:
* `KAPhy.Draw.background()` - Color defaults to white
* `KAPhy.Draw.background(brightness)` - Gray, and `brightness` determines how light it is.
* `KAPhy.Draw.background(colorObject)` - Uses a colorObject as the new background color.
* `KAPhy.Draw.background(brightness, alpha)` - Gray, with `alpha` determining transparency.
* `KAPhy.Draw.background(r, g, b)` - Typical RGB usage.
* `KAPhy.Draw.background(r, g, b, a)` - Typical RGBA usage.
## KAPhy.Draw.rect(x, y, w, h, *tl, *tr, *br, *bl)
`KAPhy.Draw.rect` simply draws a rectangle on the canvas. In the default rect mode, (x, y) is the rectangle's top left corner, w is width, and h is height. The latter four parameters are corner roundness. If `tl` is specified, all unspecified corner roundness arguments default to `tl`. Otherwise, they all default to zero.
## KAPhy.Draw.ellipse(x, y, w, h)
`KAPhy.Draw.ellipse` draws an ellipse. In the default ellipse mode, (x, y) is the center, w is the horizontal diameter, and h is the vertical diameter.
## KAPhy.Draw.arc(x, y, w, h, start, stop)
`KAPhy.Draw.arc` draws an arc, in a cake/pie slice style. The first four parameters are the same as ellipse, and the others specify the start/stop angles of the "slice".
## KAPhy.Draw.ellipseSection(x, y, w, h, start, stop)
`KAPhy.Draw.ellipseSection()`, while similar to `KAPhy.Draw.arc()`, draws the section differently. Rather than a pie slice, it draws it more like the shape of a filled-in opening-parenthese (.
## KAPhy.Draw.line(x1, y1, x2, y2)
`KAPhy.Draw.line()` draws a stroke-only line from one endpoint to the other.
## KAPhy.Draw.poly(x1, y1, x2, y2, ...)
`KAPhy.Draw.poly()` draws a polygon with each vertex specified by the arguments. For example, (x1, y1) is a vertex, as is (x2, y2)
## KAPhy.Draw.text(content, x, y)
`KAPhy.Draw.text()` renders a given string of text at a given x and y. In the default text modes, y is the bottom of the first line and x is the left of the string.

Note: "\n" support has not yet been added, though it will likely be supported in the next update.
## Path Commands
### KAPhy.Draw.beginShape()
Initiate a path, putting the renderer in "Shape Mode". While in shape mode, non-path shape commands, color commands, and transform commands *cannot be used*.
### KAPhy.Draw.endShape()
End the current path, disabling Shape Mode and rendering the shape that the path defined.
### KAPhy.Draw.vertex(x, y)
Add a normal vertex to the path.
### KAPhy.Draw.quadVertex(cx, cy, x, y)
Add a quadratic-ly curved vertex, with a single control point.
### KAPhy.Draw.bezierVertex(cx1, cy1, cx2, cy2, x, y)
Add a cubic bezier vertex, with two control points instead of one.
## Related Pages
* [Color Basics](https://github.com/TemporalFuzz/KAPhy/wiki/Color-Basics)
* [Image Basics](https://github.com/TemporalFuzz/KAPhy/wiki/Image-Basics)