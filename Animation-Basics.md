## Animation Class
The Animation class is an extremely simple class that can easily implement smooth transitions. It does not automatically animate a target value, but this makes it more intuitive, and more adaptable.
## Defining an Animation
An animation is defined based on some simple parameters, in this way:
```javascript
var animationExample = new KAPhy.Canvas.Animation({
    duration: 1000,//How long the animation lasts, in milliseconds.
    start: 0,//The value that the animation starts at. Defaults to 0.
    final: 0,//The value that the animation ends at. Defaults to 1.
    transition: "linear",//The type of transition the animation uses. Defaults to linear.
}, true);//Whether the animation is looped. If not, it will return `final` after completed.
```
## Using an Animation
An animation's current value can be gotten at any time with `animationExample.getValue()`. This is where the animation currently is. At the time it's created, the animation's value will be `start`, and, at the end (or after it) the animation's value will be `final`. The values in between depend on the transition, but they will always be between 0 and 1. You can also determine if the animation is expired with `animationExample.isExpired()`. When the animation is looped, this will *always* return true. If a non-looped animation is expired, it's `getValue()` method will return 1.

Note: On animations, `animationExample.getValue(n)` returns the value of the animation n milliseconds in the future (or in the past, if it's negative).
## Transitions
Valid transitions are: linear, easeInSine, easeOutSine, easeInOutSine, easeInQuad, easeOutQuad, easeInOutQuad, easeInCubic, easeOutCubic, easeInOutCubic, easeInQuart, easeOutQuart, easeInOutQuart, easeInQuint, easeOutQuint, easeInOutQuint. Any other values will default to linear.
## What are AnimationSets?
`AnimationSet`s are sequentially run animations, useful for creating interesting transitions, or animating in and then animating out. You can define one like this:
```js
var animationSetExample = new KAPhy.Canvas.AnimationSet([
    animationData1,//The data object used to create the first segment
    animationData2,//The data object used to create the second segment
    ...//et cetera
], false);//Whether the animation set is looped. If not, it will return `final` once completed.
```
## Using an AnimationSet
An `AnimationSet` can be used just like an `Animation` - `animationSetExample.getValue()` returns the current value, and `animationSetExample.isExpired()` returns whether the animation is expired. However, `animationSetExample.getValue()` can't take the `n` argument like an animation can.
## Related Pages
* [Transformation Basics](https://github.com/TemporalFuzz/KAPhy/wiki/Transformation-Basics) - Animations and Transformations can make some sick transitions