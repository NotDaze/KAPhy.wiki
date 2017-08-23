## Images Object
This is a giant object literal linking image names to KA image URLs. It makes it much easier to find and load images.
## KAPhy.Draw.loadImage(imageName, onLoad)
This loads an image. The first argument is the image name, a key of the `Images` object, whereas the second is a function called when the image finishes loading.
## KAPhy.Draw.loadImageSet(imageSet, onFinish)
`imageSet` is an array of strings (which represent keys of the `Images` object). For every element of `imageSet`, that image will be loaded. When all images are loaded, `onFinish` will be called. From inside onFinish, `this` will be an array of the loaded images.
## KAPhy.Draw.image(image, x, y, [w, h], [sx, sy, sw, sh])
This draws an image on the canvas. The first five (image, x, y, w, and h) are straightforward. The last four (sx, sy, sw, and sh) are optionally used to specify a section of the image that will actually be used. This can essentially "crop" images.
## KAPhy.Draw.get(x, y, [w, h])
This is the equivalent of `get()` in PJS. It simply takes part of a canvas and converts it to an image, which can then be drawn with `KAPhy.Draw.image()`. When used with two arguments (x, y), it returns a color object representing the canvas' color at that pixel.
## Related Pages
* [Color Basics](https://github.com/TemporalFuzz/KAPhy/wiki/Color-Basics)
* [Shape Basics](https://github.com/TemporalFuzz/KAPhy/wiki/Shape-Basics)