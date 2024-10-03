If you're already familiar with p5.js, you'll find yourself right at home with q5.js!

Yet, q5 does not aim to be fully backwards compatible with the p5 or Processing Java APIs.

Here's how q5 is different:

- `createCanvas` must be run before any rendering functions are called. Unlike in p5, it can be run anytime after a `Q5` instance is created, even in `preload`. If `noCanvas` isn't run before the draw loop starts, then q5 will run `createCanvas(100, 100)` automatically.
- `createImage`, `loadImage`, and `createGraphics`: as a last parameter to these functions, `opt` (options) object, users can specify canvas context attributes for an image or graphic. `opt.alpha` is set to true by default.
- `loadImage` and other loading functions don't support a failure callback. If an asset fails to load, q5 will simply throw an error. A backup asset could then be lazy loaded with a check for if the intended asset loaded or not.
- `fill`, `stroke`, and `background` can accept any CSS color string.
- `color` function only accepts numeric input, hex, and common named colors. It doesn't parse strings like `color('hsl(160, 100%, 50%)')`.
- `colorMode` supports 'rgb', 'srgb', and 'oklch'. Other color modes, like hsv, are outdated.
- `red`, `green`, and `blue` functions were removed, in q5 color components like `color.r` (red) are accessible on color objects which is more idiomatic to JavaScript.
- `noise` function's default noise algorithm is perlin noise. p5's default noise is called "blocky" noise in q5 and using it requires loading the src/q5-noisier.js module.
- `tint` doesn't change the opacity of an image, instead the tint's alpha value specifies how strong the tint should be. To dynamically change the opacity of anything drawn to the canvas, use `opacity(globalAlpha)`.
- `image.trim()` is a new function that removes transparent pixels from the edges of an image. In p5 `trim(str)` removes whitespace from strings, use JavaScript's `string.trim()` for that in q5.
- `image.copy()` creates a copy of an image, same as calling `image.get()` with no parameters.
- `inset`/`image.inset` is equivalent to `copy`/`image.copy` in p5. It can be used to create detail insets, displaying a subsection of an image at a larger scale.
- `log` in q5 is a shortcut for `console.log`, not `Math.log`.

Q5 WebGPU renderer differences:

- The default color mode is RGB in 0-1 "float" format: `colorMode(RGB, 1)`.
- The origin of the canvas (0, 0) is in the center, not the top left.
- Mouse and touch coordinates correspond to canvas pixels.
- For now, strokes are only implemented for the `point`, `line`, and `textImage` functions.