## Animation Class
The Animation class is an extremely simple class that can easily implement smooth transitions. It is not automated (it doesn't automatically animate something with a function), but this makes it more intuitive, and more adaptable.
## Defining an Animation
An animation is defined based on some simple parameters, in this way:
```javascript
var animationExample = new Animation({
    duration: 1000,//How long the animation lasts, in milliseconds.
    start: 0,//The value that the animation starts at. Defaults to 0.
    final: 0,//The value that the animation ends at. Defaults to 1.
    transition: "linear",//The type of transition the animation uses. Defaults to linear.
});
```
## Using an Animation
An animation's current value can be gotten at any time with `animationExample.getValue()`. This is where the animation currently is. At the time it's created, the animation's value will be `start`, and, at the end (or after it) the animation's value will be `final`. The values in between depend on the transition, but they will always be between 0 and 1.
## Transitions
Valid transitions are: linear, easeInSine, easeOutSine, easeInOutSine, easeInQuad, easeOutQuad, easeInOutQuad, easeInCubic, easeOutCubic, easeInOutCubic, easeInQuart, easeOutQuart, easeInOutQuart, easeInQuint, easeOutQuint, easeInOutQuint. Any other values will default to linear.
## Related Pages
* [Transformation Basics](https://github.com/TemporalFuzz/KAPhy/wiki/Transformation-Basics)