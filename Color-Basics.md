## Color Objects
Color Objects are extremely simple color structures. When `KAPhy.Draw.getFill()` or `KAPhy.Draw.getStroke()` is used, they return Color Objects.

Color Objects have four self-explanatory properties: `r`, `g`, `b`, and `a`
For example, to get the current fill's blue value, you would use `KAPhy.Draw.getFill().b`

Note: `KAPhy.Draw.get()` (in the image folder), when used with two arguments, returns a Color Object.

## KAPhy.Draw.fill()
`KAPhy.Draw.fill()` is a simple concept but complex in implementation. There are six ways to use `KAPhy.Draw.fill()`:
 * `KAPhy.Draw.fill()` - When this function is used without arguments, it sets the fill color to white.
 * `KAPhy.Draw.fill(brightness)` - When used with one integer argument, it sets the fill to a specified shade of gray.
 * `KAPhy.Draw.fill(brightness, a)` - Same as above, but additionally has transparency.
 * `KAPhy.Draw.fill(r, g, b)` - Traditional r, g, b usage.
 * `KAPhy.Draw.fill(r, g, b, a)` - Traditional r, g, b, a usage.
 * `KAPhy.Draw.fill(colorObject)` - Sets the fill based on a color object.
## KAPhy.Draw.stroke()
`KAPhy.Draw.stroke()` is the same as `KAPhy.Draw.fill()` in all aspects, except for the fact that it edits the stroke color, not the fill color.
## KAPhy.Draw.getFill()
`KAPhy.Draw.getFill()` simply returns a color object that represents the current fill color.
## KAPhy.Draw.getStroke()
`KAPhy.Draw.getStroke()`, similarly to `KAPhy.Draw.getFill()`, returns a color object that represents the current stroke color.
## KAPhy.Draw.strokeWeight()
`KAPhy.Draw.strokeWeight` can be used in two ways:
 * KAPhy.Draw.strokeWeight() - Sets the stroke weight to zero
 * KAPhy.Draw.strokeWeight(newWeight) - Sets the stroke weight to `newWeight`
## KAPhy.Draw.getStrokeWeight()
`KAPhy.Draw.getStrokeWeight()` returns the current stroke weight as a number.
## KAPhy.Draw.noStroke()
`KAPhy.Draw.noStroke()` sets the stroke color to transparent black.
## Related Pages
* [Shape Basics](https://github.com/TemporalFuzz/KAPhy/wiki/Shape-Basics)
* [Image Basics](https://github.com/TemporalFuzz/KAPhy/wiki/Image-Basics)