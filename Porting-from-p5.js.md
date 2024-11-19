If you're already familiar with p5.js, you'll find yourself right at home with q5.js!

Yet, q5 does not aim to be fully backwards compatible with the p5 or Processing Java APIs.

## Differences between q5 and p5

- `createCanvas` should be called right after a `new Q5()` instance is created, before any rendering functions are used. If a canvas is not created by the user and `noCanvas` isn't run before the draw loop starts, then q5 will create a 200x200 canvas automatically.
- `fill`, `stroke`, and `background` can accept any CSS color string.
- `color` function only parses numeric input, hex, and common named colors. It doesn't parse strings like `color('hsl(160, 100%, 50%)')`.
- `colorMode` supports 'rgb', 'srgb', and 'oklch'. Other color modes, like hsv, are outdated and have been superseded by oklch.
- `red`, `green`, and `blue` functions were removed. In q5, color components like `color.r` (red) are accessible on color objects, which is more idiomatic to JavaScript.
- `noise` function's default noise algorithm is perlin noise. p5's default noise is called "blocky" noise in q5 and using it requires loading the src/q5-noisier.js module.
- `tint` doesn't change the opacity of an image, instead the tint's alpha value specifies how strong the tint should be, which is more intuitive. To dynamically change the opacity of anything drawn to the canvas, use `opacity(globalAlpha)`.
- `image` function displays images at their actual size when pixel density is 2 by default (no width and height specified). This ensures that images look crisp on displays with high pixel density.
- `image.trim()` is a new q5 function that removes transparent pixels from the edges of an image. In p5 `trim(str)` removes whitespace from strings, use JavaScript's `string.trim()` for that in q5.
- `image.copy()` creates a copy of an image, same as calling `image.get()` with no parameters.
- `inset`/`image.inset` is equivalent to `copy`/`image.copy` in p5. It can be used to create detail insets, displaying a subsection of an image at a larger scale.
- `createImage`, `loadImage`, and `createGraphics`: as a last parameter to these functions, `opt` (options) object, users can specify canvas context attributes for an image or graphic. `opt.alpha` is set to true by default.
- `loadImage` and other loading functions don't support a failure callback. If an asset fails to load, q5 will simply throw an error. Your sketch probably shouldn't run if it can't load its assets. Alternatively, you can check for if the intended asset loaded or not in setup and lazy load a backup asset.
- `image.pixelDensity` is not a function, q5 images can have a pixelDensity but it must be set in the options object when the image is created or loaded.
- `log` in q5 is a shortcut for `console.log`, not `Math.log`.

## q5 WebGPU renderer differences

- The default color mode is RGB in 0-1 "float" format: `colorMode(RGB, 1)`.
- The origin of the canvas (0, 0) is in the center, not the top left.
- Mouse and touch coordinates correspond to canvas pixels.
- strokes are implemented but `strokeJoin` is shimmed

## Internal differences

- `_angleMode` stores either 0 for radians or 1 for degrees, using numbers instead of strings improves the performance of angle mode checks.

## Not implemented in q5

- `isKeyPressed` alias for `keyIsPressed`, in p5's source code there's a comment next to it that just says "khan". I'm not sure why it exists, perhaps it was misnamed in the initial versions of p5 and was kept for backwards compatibility.
- `focused` boolean not implemented correctly in p5 as of v1.11 (it doesn't get updated after the sketch starts), use `document.hasFocus()` instead.
- `image.blend` instead use a graphics object to set `blendMode` and draw an image on top of another image
- `saveFrames` p5's implementation of this function is terribly slow, by their own admission it's so bad that it can crash browsers if not severely limited. Use `saveCanvas` each draw call to save frames as image files instead.
- `saveGif()` see [issue 84](https://github.com/q5js/q5.js/issues/84)

