## KAPhy.Canvas.configure(canvasEl)
This command "configures" KAPhy - It basically tells it what canvas to draw on. `canvasEl` is a canvas element (gotten with a function like `document.getElementById("CANVAS_ID_HERE")`). This command's use is necessary for most of the library to function, including *all* drawing commands, and most other `Canvas` methods.
## KAPhy.Canvas.resize(width, height)
This command resizes the canvas - It tells the canvas what dimensions to conform to. However, KAPhy goes a step further - rather than simply resizing to those dimensions, KAPhy _scales the canvas to fit the screen_, while maintaining the aspect ratio. What this means is that KAPhy processes everything as though the dimensions were those that you had specified, but the canvas is actually bigger (or, if you want, smaller). This makes a fully, and automatically, scalable canvas. It also allows you to change or even *animate* the canvas dimensions mid-program (though I don't know why anyone would want to animate it).
## KAPhy.Canvas.toPixels(canvasUnits)
This command returns the conversion of "canvas units" to pixels, returning the canvas' units from KAPhy's units.
## KAPhy.Canvas.toCanvasUnits(pixels)
This command returns the conversion of pixels to "canvas units", returning KAPhy's units from the actual canvas' units.
## KAPhy.Canvas.deconfigure()
This command undoes the configuration, in case you want to reconfigure to a different canvas (though, again, I don't know why you would want to).