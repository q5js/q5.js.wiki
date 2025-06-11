The [WebGPU](https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API) graphics API is the successor to WebGL.

As of February 2025, WebGPU is fully supported in Google Chrome and Edge. 🎉

In June 2025, Apple announced that Safari 26 will have default support for WebGPU.

## Why use q5 WebGPU?

q5 WebGPU is many times faster than p5.js, in common use cases.

Comprehensive test results comparing q5.js to other graphics libraries is coming soon.

When you intend for a q5.js sketch to use WebGPU, but WebGPU is not supported on a viewer's browser, q5 will put a warning in the console, apply a compatibility layer, and display the sketch with the fallback Canvas2D renderer.

## Basic Usage

To use q5's WebGPU renderer, run `Q5.webgpu()` after the creation of any file level variables.

```js
let message = "Hello world!";

Q5.WebGPU();

function setup() {
  createCanvas(200, 100);
  text(message, 0, 0);
}
```

Note that with this method of using q5 WebGPU, you can only use q5 functions and variables inside q5 functions like `setup` and `draw`, similar to p5's limited global mode. You'll need to use the `preload` function if you want to preload assets.

Try it out with the OpenProcessing online code editor!

https://openprocessing.org/sketch/2534845

## q5 WebGPU differences

- The origin of the canvas (0, 0) is in the center, not the top left.
- The default color mode is RGB in 0-1 "float" format: `colorMode(RGB, 1)`.
- Unlike in p5's WebGL mode, mouse and touch coordinates align with canvas pixel values.
- Fonts must be loaded in [MSDF format](#text-rendering).

## Module Usage

Note that `Q5.WebGPU` is an async function, so [top level global mode](https://github.com/q5js/q5.js/wiki/Top%E2%80%90Level-Global-Mode) can only be achieved inside a JS module.

Set the type of your sketch to "module" in your html.

```html
<script type="module" src="sketch.js">
```

Await for `Q5.WebGPU()` to return a Q5 instance (`q`), which you can then use to set q5 functions such as `draw`. This is necessary because q5 can not "see" functions created in a module's scope.

```js
let q = await Q5.WebGPU();

createCanvas(200, 200);
noStroke();

q.draw = function () {
  clear();
  rect(50, 50, 100, 100);
};
```

`createCanvas` should be called before any loading or rendering functions are used. 

If you'd like to know the technical reasons why `Q5.WebGPU` had to be an async function, it's because [`GPU.requestAdapter`](https://developer.mozilla.org/en-US/docs/Web/API/GPU/requestAdapter) and `GPUAdapter.requestDevice` are async functions. A [`GPUDevice`](https://developer.mozilla.org/en-US/docs/Web/API/GPUDevice) is needed before anything can be drawn to a WebGPU canvas.

## Text Rendering

The q5 WebGPU text renderer uses multi-channel signed distance fields (MSDF) for high performance and high quality text rendering. Text can be rapidly recolored, rotated, and scaled without any loss in quality or performance.

MSDF, introduced by Chlumsky Viktor in his master's thesis ["Shape Decomposition for Multi-channel Distance Fields" (2015)](https://dspace.cvut.cz/bitstream/handle/10467/62770/F8-DP-2015-Chlumsky-Viktor-thesis.pdf), improves upon the signed distance field (SDF) technique, popularized by Chris Green and [Valve Software](https://www.valvesoftware.com/en/) in ["Improved Alpha-Tested Magnification for Vector Textures and Special Effects" (2007)](https://steamcdn-a.akamaihd.net/apps/valve/2007/SIGGRAPH2007_AlphaTestedMagnification.pdf).

| SDF                                                                                                                  | MSDF                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| ![demo-sdf16](https://user-images.githubusercontent.com/18639794/106391905-e679af00-63ef-11eb-96c3-993176330911.png) | ![demo-msdf16](https://user-images.githubusercontent.com/18639794/106391899-e37ebe80-63ef-11eb-988b-4764004bb196.png) |

For convenience, if no font is loaded before `text` is run, then q5's default "sans-serif" MSDF font is loaded: https://q5js.org/fonts/sans-serif-msdf.json

!["sans-serif" msdf texture](https://q5js.org/fonts/sans-serif.png)

This 512x512 msdf texture (207kb) was made with the [Microsoft YaHei](https://learn.microsoft.com/typography/font-list/microsoft-yahei) font and stores every character visible on a standard English keyboard, letters with diacritics (accents) used in European languages, and mathematical symbols.

```
!"#$%&'()\*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^\_`abcdefghijklmnopqrstuvwxyz{|}~¡¢£¥©®°²³´·¹º¿ÀÁÂÃÄÅÆÇÈÉÊËÌÍÎÏÐÑÒÓÔÕÖ×ØÙÚÛÜÝÞßàáâãäåæçèéêëìíîïðñòóôõö÷øùúûüýþÿ‘’“”ΑαΒβΓγΔδΕεΛλΠπΣσΩω∴∵─│┌┐└┘├┤┬┴┼▀▄█▌▐▓▒░←↑→↓↔↕↖↗↘↙«»µτΦΘ∞≡±≈∙√ⁿ
```

> Do you think any other characters ought to be included in the default set? Let us know! https://github.com/q5js/q5.js/issues

### Create a MSDF Font

You can choose a custom set of characters and convert fonts to MSDF format by using the [msdf-bmfont-xml](https://msdf-bmfont.donmccurdy.com/) website, created by Don McCurdy.

Optionally, you can use q5's [msdf-minifier](https://github.com/q5js/q5.js/blob/main/fonts/msdf-minifier.js) node.js script to reduce the size of the MSDF json file.

### Load a MSDF font

Fonts must be in MSDF format with the file ending "-msdf.json".

```js
Q5.WebGPU();

function preload() {
  loadFont('arial-msdf.json');
}

function setup() {
  createCanvas(200, 200);
}

function draw() {
  fill(0.71, 0.92, 1);
  text('Hello, World!', mouseX, mouseY);
}
```

### Displaying Emojis

Full color emoji characters can't be rendered using the MSDF technique, so draw them using [`textImage`](https://q5js.org/learn/#textImage).

## Advanced Usage

See the wiki page on ["Custom Shaders in q5 WebGPU"](https://github.com/q5js/q5.js/wiki/Custom-Shaders-in-q5-WebGPU)
