KAPhy's Physics are designed to be easy to use, but that can only go so far in a physics engine like this one. I'll try to improve the system in the future, but here are some of the basics:
## Circles
Circles are one of the two most fundamental parts of the physics engine (the other being Lines). Here's how you can create one in your program:
```javascript
var circleExample = new KAPhy.Physics.Circle({
    pos: new Vector2(x, y),//This defines the position of the circle (in Canvas Units). ALWAYS include a position.
    vel: new Vector2(vx, vy),//This is the velocity (in Canvas Units). If unspecified, defaults to (0, 0)
    bcf: n,//Should be BETWEEN zero and one. Determines how much velocity is retained upon collision with a circle or line. Defaults to 0.75
    rad: r,//The radius of the circle, in Canvas Units. Defaults to 15.
    mass: m,//The mass of the circle. Defaults to 1.
});
```
You can also set a "move" method like this:
```javascript
circleExample.move = function() { ... };
```
Using this method you can, for example, make a circle move when certain keys are pressed.

Pretty simple, right? Each frame, you should update the circle in one of two ways:
Call `circleExample.update()`. This does nothing but update the circle physically.
Call `circleExample.display()`. This updates the circle, draws the circle (simply draws an ellipse of appropriate position and dimensions), and calls the `move` method if it has one.

(You can also use `circleExample.draw()` if you only want to draw it)

## Lines
Lines are the second major object. These are static (they can't move) line segments, and circles can bounce off of them. You can define a line like this:
```javascript
var lineExample = new KAPhy.Physics.Line({
    one: new Vector2(onex, oney),//Position of first endpoint
    two: new Vector2(twox, twoy),//Position of second endpoint
    bcf: n,//Bounce coefficient; determines how much velocity is retained after a collision. Defaults to 0.75
    rad: r,//Determines how "thick" the line segment is. Defaults to 4.
});
```

Lines have no update or move properties like circles do. However, you can draw your line with `lineExample.draw()`, which simply draws a line of the appropriate weight and endpoints. (This line's weight is currently slightly inaccurate with certain canvas dimensions).

## Constraints
Constraints are also an important part of the physics engine, though not on the level of Circles and Lines. Constraints connect two circles and cause them to have a repulsive and/or attractive effect. Each Constraint has a length, a rigidity, and its nodes (the circles it connects). There are six types of constraints:
* `KAPhy.Physics.Spring` - Simply applies a springy effect to its nodes, loosely compelling them to the constraint's length distance apart. Setting the rigidity too high (15 is the recommended maximum) will cause a lot of bugs.
* `KAPhy.Physics.Rod` - Same spring effect as the Spring, but with an added compensation effect for massive rigidity. The recommended rigidity maximum is 60 with rods (and related constraints).
* `KAPhy.Physics.Bungee` - Same as spring, but only applies the effect when the nodes are FARTHER than the constraint's length, preventing them from getting far apart (but not close together)
* `KAPhy.Physics.Cord` - Same as Bungee, but has the Rod's compensation effect.
* `KAPhy.Physics.Compressor` - Similar to Bungee, but applies the effect when the nodes are CLOSER than the constraint's length, preventing them from getting close together (but not far apart).
* `KAPhy.Physics.Extender` - Same as Compressor, but has the Rod's compensation effect.

Regardless of type, Constraints all are defined like this:
```javascript
var constraintExample = new KAPhy.Physics.CONSTRAINT_TYPE({
    one: circleExample,//First node
    two: circleExampleTheSecond,//Second node
    rigidity: r,//How rigid the constraint is. Don't exceed 15 for springy constraints, and 60 for compensated ones.
    length: n,//How long the constraint is. Defaults to the distance between the two nodes.
});
```

Constraints can be updated with `constraintExample.update();`, drawn with `constraintExample.draw()`, or both with `constraintExample.display()`

Constraints and circles can be united into larger, more complex shapes, whether squishy or (mostly) rigid. You'll get the hang of it pretty fast, and even if you don't, just ask me on my [KA Profile](https://khanacademy.org/profile/maxzman14) or KAPhy's [Official Discord Server](https://discord.gg/VjVw6ru)

## Related Pages
Nothing here yet!