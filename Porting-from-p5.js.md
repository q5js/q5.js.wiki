If you're already familiar with p5.js, you'll find yourself right at home with q5.js! 🏠

q5 is largely backwards compatible with p5 v1, but we also took opportunities to add new features, cut outdated cruft, and modernize aspects of the API. 🤝

## Differences between q5 and p5 v2

When q5 is loaded as a JavaScript Module, q5 WebGPU is the default renderer. It is also the default in q5's documentation.

- In q5 WebGPU, the origin is in the center, not the top-left like in p5's default P2D renderer.
- In q5 WebGPU, mouse position corresponds to canvas pixel coordinates. In p5's WebGPU mode the mouse origin is still top-left even though the canvas origin is in the center.
- In q5 WebGPU, the default color mode is HDR RGB float 0-1. In p5 it is RGB integer 0-255.
- q5 supports both p5 v1's `preload` system and p5 v2's `async setup` loading with promises. p5 v2 doesn't support preloading without the preload compatibility addon.
- In p5 v2 `P2D_HDR` must be passed as the renderer param to `createCanvas`, but in q5 this is unnecessary since q5's default color space is display-p3 on devices that support HDR. This can be changed via [`Canvas`][Canvas] options.
- q5 automatically maps RGB, HSL, and HSB colors to the display-p3 gamut on devices that support HDR, p5 v2 lacks this capability.
- In q5, gamut can be specified in the [`colorMode`][colorMode] function. In p5 v2, gamut can only specified for RGB formatted colors using the constant `RGB_HDR`.

## Differences between q5 and p5 v1

q5's default renderer in classic scripts is called "c2d", it uses [CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D) (aka Canvas2D), just like P2D mode in p5.

- If a canvas is not created by the user and [`noCanvas`][noCanvas] isn't run before the draw loop starts, then q5 will create a 200x200 canvas automatically. In p5 the default canvas size is 100x100.
- [`fill`][fill], [`stroke`][stroke], and [`background`][background] can accept any CSS color string in c2d mode.
- [`color`][color] function only parses numeric input, hex, and common named colors. In c2d mode, it will accept, but doesn't parse strings like `color('hsl(160, 100%, 50%)')` into Color objects with color components.
- [`red`][red], [`green`][green], and [`blue`][blue] functions are deprecated. These functions were needed in Processing Java because colors were stored inside a single `int` and bitwise operations were necessary to extract color components. In q5, colors are JS objects and their components can be accessed as properties like `myColor.red`, which is more idiomatic to JS.
- `color.setRed`, `sound.setVolume`, and similar Java style getter/setter functions on objects are deprecated. Set object properties directly, for example `myColor.red = 200` and `mySound.volume = 0.5`.
- [`noise`][noise] function's default noise algorithm is perlin noise. p5's default noise is not real perlin noise, it's called blocky noise in q5 and using it requires loading the q5-noisier module.
- [`tint`][tint] function's second parameter doesn't change the opacity of an image, instead the tint's alpha specifies how strong the tint should be. To dynamically change the opacity of an image, use [`opacity`][opacity](globalAlpha).
- [`element.style`](https://q5js.org/learn/?webgpu#createEl) is not a function, it provides direct access to the [element's style property](https://developer.mozilla.org/docs/Web/API/HTMLElement/style).
- [`image`][image] function displays images at their actual size when pixel density is 2 and dimensions are not specified as input parameters. This ensures that images look crisp on modern displays. Run [`defaultImageScale(1)`][defaultImageScale] to match the behavior of p5. See the ["Default Sizing of Images"](https://github.com/q5js/q5.js/wiki/Developer-Log#changing-the-default-display-size-for-images--october-23-2024) dev log for more info.
- [`image.trim`][trim] is a new q5 function that removes transparent pixels from the edges of an image. In p5 `trim(str)` removes whitespace from strings, use JavaScript's `string.trim` for that in q5.
- [`image.copy`][copy] creates a copy of an image, same as calling `image.get` with no parameters.
- [`inset`][inset]/[`image.inset`][inset] is equivalent to the misnamed `copy`/`image.copy` in p5. It can be used to create detail insets, displaying a subsection of an image at a larger scale.
- [`createImage`][createImage], [`loadImage`][loadImage], and [`createGraphics`][createGraphics]: as a last parameter to these functions, `opt` (options) object, users can specify canvas context attributes for an image or graphic. `opt.alpha` is set to true by default.
- [`loadImage`][loadImage] and other load* loading functions do support success callbacks, but their use is deprecated and undocumented, and they don't support a failure callbacks. Use `then` and `catch` with promise based loading instead.
- `image.pixelDensity` is not a function. q5 images can have a pixelDensity but it must be set in the options object when the image is created or loaded.
- [`log`][log] in q5 is a shortcut for `console.log`, not `Math.log` which is [`loge`](loge) in q5.

## Not implemented in q5

- `focused` boolean is not implemented correctly in p5 as of v1.11 (it doesn't get updated after the sketch starts), use `document.hasFocus()` instead.
- `image.blend` function, instead use a graphics object, set [`blendMode`][blendMode], and draw an image
- `saveFrames` function in p5 is terribly slow, by their own admission it can crash browsers if not severely limited. In q5, use [`saveCanvas`][saveCanvas] each draw call to save frames as image files instead.
- `saveGif` function see [issue 84](https://github.com/q5js/q5.js/issues/84)


[Canvas]: https://q5js.org/learn/#Canvas
[colorMode]: https://q5js.org/learn/#colorMode
[noCanvas]: https://q5js.org/learn/#noCanvas
[fill]: https://q5js.org/learn/#fill
[stroke]: https://q5js.org/learn/#stroke
[background]: https://q5js.org/learn/#background
[color]: https://q5js.org/learn/#color
[red]: https://q5js.org/learn/#red
[green]: https://q5js.org/learn/#green
[blue]: https://q5js.org/learn/#blue
[noise]: https://q5js.org/learn/#noise
[tint]: https://q5js.org/learn/#tint
[opacity]: https://q5js.org/learn/#opacity
[image]: https://q5js.org/learn/#image
[defaultImageScale]: https://q5js.org/learn/#defaultImageScale
[trim]: https://q5js.org/learn/#trim
[copy]: https://q5js.org/learn/#copy
[inset]: https://q5js.org/learn/#inset
[createImage]: https://q5js.org/learn/#createImage
[loadImage]: https://q5js.org/learn/#loadImage
[log]: https://q5js.org/learn/#log
[loge]: https://q5js.org/learn/#loge
[load]: https://q5js.org/learn/#load
[createGraphics]: https://q5js.org/learn/#createGraphics
[blendMode]: https://q5js.org/learn/#blendMode
[saveCanvas]: https://q5js.org/learn/#saveCanvas
