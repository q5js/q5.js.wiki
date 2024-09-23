## Research on realtime text rendering in WebGPU : September 22, 2024

I came across this awesome video on GPU text rendering and my interest was piqued by the SDF rendering technique.
https://youtu.be/SO83KQuuZvg?si=7zhjyiuUccCIMg3C&t=1703

At the end of the video's coverage of SDF, this paper is referenced: ["Shape Decomposition for Multi-channel Distance Fields" by Chlumsky Viktor](https://dspace.cvut.cz/bitstream/handle/10467/62770/F8-DP-2015-Chlumsky-Viktor-thesis.pdf)

MSDF improves on SDF by preserving sharp corners in text, which greatly increases the overall quality of the final rendered text. It seems perfect for q5.js as it wouldn't require opentype.js (171kb minified).

The author of this technique created, [msdfgen](https://github.com/Chlumsky/msdfgen), an open source MIT licensed C++ based tool for creating msdf files. Sadly it seems no one has made a JS or wasm port of it yet.

I found [msdf-bmfont-xml](https://github.com/soimy/msdf-bmfont-xml) which is node.js based, but it uses msdfgen behind the scenes.
https://github.com/soimy/msdf-bmfont-xml/blob/master/index.js

Recently Chlumsky authored his own C++ tool for text atlas generation, [msdf-atlas-gen](https://github.com/Chlumsky/msdf-atlas-gen), last updated in June 2024. It seems that over the years he expanded on his previous technique to create 4 channel "MTSDF" files, which utilize the alpha channel to store "Soft effects": "effects that use true distance, such as glows, rounded outlines, or simplified shadows". How incredible!

I would take the higher quality text rendering in exchange for slightly slower performance compared to SDF, yet the source files for msdfgen weigh in at +300kb, not including build files. These are quite verbosely written C++ files though, so I'd expect a minified JS port could be significantly smaller.

But as a catch 22, it seems that to actually create the MSDF textures from .ttf or .otf font files, a JS port of msdfgen would need to load the vectors from those files, which would de facto require using opentype.js or a similar library, which we wanted to avoid in the first place. Ahhh.

Although SDF texture generation from a typical font file could be done just using Canvas2D and compute shaders, I don't want to cop out and do that. I'm determined to provide something newer and better in q5, otherwise what's even the point?
https://protectwise.github.io/troika/troika-three-text/  
https://medium.com/@clashofcoins/implementing-sdf-text-rendering-in-pixi-js-3cf78614071d

So all this to say that users would need to provide their own msdf texture and atlas files for realtime text rendering using this technique in q5, which I don't think is a bad tradeoff given the results.

Check out this website which makes an API call to a server that runs msdf-bmfont-xml, it enables users to convert characters from a font file into .png msdf images and corresponding text atlases in .json format.
https://msdf-bmfont.donmccurdy.com/

Luckily, MSDF support has already been implemented in WebGPU! All I need to do is figure out how to integrate it into q5. 😅
https://webgpu.github.io/webgpu-samples/?sample=textRenderingMsdf#msdfText.wgsl

## Text Caching System Upgraded : September 20, 2024

> Tests use work in progress v2.4.7 of q5.js

https://aijs.io/editor?user=quinton-ashley&project=textCacheTest

The following tests of the `text` function were performed on my Apple M1 chip 2020 Macbook Air in Google Chrome v128.0.6613.138 (arm64), letting each test run for 5 seconds and double checking to make sure the results were consistent.

Results are shown as a percent of CPU+GPU processing power used if 60fps was achieved or fps count.

| Calls | Test Scenario       | p5 WebGL | p5 P2D   | q5 q2d | q5 WebGPU |
| ----- | ------------------- | -------- | -------- | ------ | --------- |
| 289   | unique text content | ✅ 25%   | ✅ 18%   | ✅ 5%  | ✅ 11%    |
| 1681  | 2 string pattern    | ❌ 20fps | ✅ 20%   | ✅ 12% | ✅ 2%     |
| 1681  | unique text content | ❌ 15fps | ✅ 50%   | ✅ 25% | ✅ 20%    |
| 6561  | 2 string pattern    | ❌ 1fps  | ⚠️ 93%   | ✅ 20% | ✅ 20%    |
| 6561  | unique textcontent  | ❌ 0fps  | ❌ 50fps | ⚠️ 80% | ✅ 62%    |

Side note: Curiously q5 q2d is faster than p5 P2D. I noticed that changing `ctx.font` is a slow operation, so q5 only changes it when necessary instead of every time `text` is used. I think this must be enabling some kind of internal Chrome optimization.

The WebGPU and WebGL APIs lack Canvas2D's built-in, fast HTML5 based text rasterization. How then, does q5 WebGPU perform so well in these tests? It uses a text caching system (and these tests are quite biased towards showing off its strengths).

In p5.js WebGL mode, text is drawn directly to the canvas. This is a complex task, since letters have intricate geometry: thus many triangles must be used to render text at high resolutions. This is not necessarily a bad approach, but p5's implementation is certainly very slow. p5 also depends on opentype.js for this, which is 528kb (171kb minified), so a different approach was needed to keep q5 lightweight.

Internally, q5's WebGPU renderer uses a q5 graphics object to draw text to a Canvas2D canvas via `createTextImage`, then converts that canvas to a WebGPU texture. Each texture is cached, so it doesn't have to be recreated every frame that users want to display the same text.

If a program displays text content that doesn't change, then the text caching system will be a huge performance boost, since it won't have to re-render the text. I created this system with p5play users in mind, since games often display the same text content across multiple frames, think of UI elements, menus, gamertags, etc.

BUT if a program frequently changes the content, size, and/or color of the text it displays, performance becomes abysmal, since new textures have to be created every frame.

Let's try another set of tests that highlight the weakness of always using the text caching system.

| Calls | Test Scenario          | p5 WebGL | p5 P2D | q5 q2d | q5 WebGPU |
| ----- | ---------------------- | -------- | ------ | ------ | --------- |
| 25    | unique content & color | ✅ 6%    | ✅ 6%  | ✅ 5%  | ✅ 25%    |
| 289   | unique content & color | ✅ 30%   | ✅ 25% | ✅ 20% | ❌ 12fps  |
| 1681  | unique content & color | ❌ 30fps | ⚠️ 90% | ✅ 70% | ❌ 0fps   |

Changing text fill color causes so many new textures to be created by q5 WebGPU's `text` function each frame that the sketch slows to a crawl and actually crashes. Why it crashes is currently unclear to me. It seems related to JavaScript's garbage collection, which maybe can't keep up with how many q5 images and GPU textures are being created and deleted.

https://stackoverflow.com/questions/18364175/best-practices-for-reducing-garbage-collector-activity-in-javascript

Needless to say this is unacceptable, so I will explore some ideas on how to improve q5 in this regard. For now, if you'd like to render a lot of dynamic text, use q2d mode.

## Misconceptions about the WebGPU API : September 12, 2024

When I started working on the experimental q5 WebGPU renderer, I'd never done any lower level graphics programming before. I really enjoy using the WebGPU API (especially with help from ChatGPT) but I had many misconceptions about it (and I still might be wrong about some of this info lol) so I thought I’d reflect on my current understanding.

I thought that bind groups were going to be pipeline specific, since when a pipeline is created it takes bind group layouts as input. Yet, it seems binding groups are more like a shared pool of memory. You only get four groups but they can have a lot of entries.

I thought that I could place an array of images into a bind group and easily access them in the shader, but that’s not really possible. Texture 2d arrays can be made, but they can't store different sized textures. Bind groups can store many textures as separate entries but then they can't be accessed in the fragment shader function in a switch or if statement, which does make sense: checking conditions would be very slow over millions of image texture sample calls. So instead it seems that before drawing each image they need to be set in bind group memory. Does this mean only one image can be stored in gpu memory at a time? Not sure.

I think it’ll be best to organize bind group memory by the frequency that it's modified. Bind group 0 can store uniforms like the size of the canvas, which rarely or never changes. Bind group 1 can store data that’s updated either never or every frame: transformations. Bind group 2 can store data that’s updated every frame: colors. Bind group 3 is for image data which may be set multiple times per frame.

Vertex buffers are also shared memory and I found it's best to just keep them separate, so the shape drawing vertices are at buffer 0 and image vertices are at buffer 1, with an empty buffer layout at 0 to pad the vertex layout for the image pipeline.

Speaking of vertex buffers, ChatGPT recently informed me that's it's possible to map memory directly to the GPU, so no need to convert to a Float32Array in CPU memory just to transfer it to the GPU. Although I haven't been able to get this working yet, this approach could potentially be a big optimization, since conversion to Float32Array takes up to 20% of render time in my tests.

Still a lot of work to do before the official v3 release! Next on my list is text rendering.

## Transformations and color blending in q5-webgpu! : September 5, 2024

q5 is on track to become the world's first 2D WebGPU library!

For v2.2, I spent a lot of time trying out different implementations of transformations to see what would be fastest. I learned that matrix multiplication is very fast on GPUs, since they have hardware dedicated to it.

I also learned that translations are really slow with the Canvas2D renderer. p5play uses `translate` when drawing every sprite lol, so I may try editing p5play to avoid using the `translate` function when a sprite has no rotation.

It's rumored that Apple will release WebGPU in Safari on September 16th, making it standard for ~90% of internet users. I'd love to have image rendering in webgpu and an initial version of the docs ready by then!

## q5.js WebGPU is 16x faster than p5.js WebGL! : July 25, 2024

q5's WebGPU renderer can run sketches up to:

_3x faster than q5's q2d renderer_  
_4x faster than p5's p2d renderer_  
_16x faster than p5's webgl renderer_

The goal with q5.js is for it to become a superior alternative to p5.js for real time rendering of interactive art and games. Even though the q5 WebGPU renderer is still in the "proof of concept" stage of development, these are encouraging results!

Better performance also increases accessibility since it enables users to do more on a wide variety of devices.

Let's take a look at "Rainbow Loops", one of the sketches I used to test performance.

https://aijs.io/editor?user=quinton-ashley&project=rainbowLoops

> tests performed on a M1 MacBook Air 2020

### q5.js webgpu renderer

<img width="1680" alt="rainbowLoops_q5-webgpu" src="https://github.com/user-attachments/assets/7a94c9f1-8ecf-4047-a4a9-77850d5c2d43">

### q5.js q2d renderer

<img width="1680" alt="rainbowLoops_q5-q2d" src="https://github.com/user-attachments/assets/f7afaf29-6092-4a6b-9666-4d08a6d5a3bf">

### p5.js p2d renderer

<img width="1680" alt="rainbowLoops_p5-p2d" src="https://github.com/user-attachments/assets/646cd383-cf60-435c-95f5-8ea139e74991">

### p5.js webgl renderer

<img width="1680" alt="rainbowLoops_p5-webgl" src="https://github.com/user-attachments/assets/1ec70235-811d-4fc1-b41b-40b21c0dfb3c">

(let's ["optimize" the sketch](https://p5js.org/es/tutorials/how-to-optimize-your-sketches/) by removing over half the rects 🥲)

<img width="840" alt="rainbowLoops_halved_p5-webgl" src="https://github.com/user-attachments/assets/84b9a87c-6544-408e-bc00-cc3aaefaa95a">

Here's the p5.js WEBGL version of the "Rainbow Loops" sketch.

```js
let size;

function setup() {
  createCanvas(windowWidth, windowHeight, WEBGL);

  size = Math.min(width, height) / 2 - 10;

  angleMode('degrees');
  noStroke();
}

function draw() {
  background(0);

  for (let i = 0; i < 720; i++) {
    let r = cos(frameCount + i * 2) * 128 + 128;
    let g = sin(frameCount + i * 3) * 128 + 128;
    let b = cos(frameCount + i) * 128 + 128;
    fill(r, g, b);

    let x = cos(frameCount + i / 2 + mouseX) * size * sin(frameCount + i);
    x *= sin(frameCount + i);
    let y = sin(frameCount + i / 2 + mouseY) * size * cos(frameCount + i);
    for (let j = -5; j <= 5; j++) {
      rect(x + j * 20, y, 10, 10);
    }
  }
}
```

Here's the q5 WebGPU version.

```js
let q = await Q5.webgpu();

createCanvas();

angleMode('degrees');
noStroke();

let size = Math.min(canvas.w, canvas.h) / 2 - 10;

q.draw = function () {
  background(0);

  for (let i = 0; i < 720; i++) {
    let r = cos(frameCount + i * 2) * 0.5 + 0.5;
    let g = sin(frameCount + i * 3) * 0.5 + 0.5;
    let b = cos(frameCount + i) * 0.5 + 0.5;
    fill(r, g, b);

    let x = cos(frameCount + i / 2 + mouseX) * size * sin(frameCount + i);
    x *= sin(frameCount + i);
    let y = sin(frameCount + i / 2 + mouseY) * size * cos(frameCount + i);
    for (let j = -5; j <= 5; j++) {
      rect(x + j * 20, y, 10, 10);
    }
  }
};
```

As you can see it's a bit different. q5's WebGPU renderer can't be backwards compatible with p5.js due to the WebGPU API itself. Learn more about q5's WebGPU renderer in the [Module Info](https://github.com/q5js/q5.js/tree/main/src#module-info) section of q5's `src` folder readme.md file.

## Optimizing Performance in JavaScript : July 23, 2024

WebGPU rendering is so fast that seemingly insignificant differences in JS code can make a sizable difference in render time.

I used Chrome's Dev Tools for Performance testing and let it record for ~5 seconds each test. ChatGPT provided helpful advice and explanations of performance differences.

In general, instructing a computer to do less always leads to better performance. But performance optimization is about getting the same or roughly equivalent results with greater efficiency.

Let's take a deep dive into some discoveries I made while developing q5.

### Use local variables in frequently run JS code

Initially, when developing the q5 webgpu renderer I had everything in one file and used local variables for stacks like the `drawStack` which stores vertex counts for each shape.

```js
// main render loop
for (let i = 0; i < drawStack.length; i++) {
  $.pass.draw(drawStack[i], 1, o, 0);
  o += drawStack[i];
}
```

Yet when trying to make the code modular, like the q2d renderer modules, I noticed that nearly the same code was slower. (`$` is a reference to `this`, a q5 instance)

```js
for (let i = 0; i < $.drawStack.length; i++) {
  $.pass.draw($.drawStack[i], 1, o, 0);
  o += $.drawStack[i];
}
```

Accessing properties of an object involves more overhead because the JavaScript engine needs to look up the property in the object's prototype chain. But accessing local variables is very fast because they're stored in the function's stack frame and can be accessed directly.

Storing a local variable reference to an object property is beneficial if the property would be accessed very frequently. In my test the main render loop iterates 7920 times.

```js
let drawStack = $.drawStack;
```

This little change brought scripting usage down from 14% to 10%! I was super surprised by this because I've never even thought of it before.

### Avoid conditional branching in shader code

Which is faster? This bit of wgsl shader code always calculates the mix between colors, even if colorIndex is an integer.

```wgsl
let index = u32(colorIndex);
return mix(uColors[index], uColors[index + 1u], fract(colorIndex));
```

This code checks if colorIndex is an integer to avoid doing the color mixing calculation.

```wgsl
let index = u32(colorIndex);
let f = fract(colorIndex);

if (f == 0) {
  return uColors[index];
}
return mix(uColors[index], uColors[index + 1u], f);
```

The first code segment actually performs ~20% better! That's because there's not much difference for the GPU between doing the simple calculation or not, but the `if` statement does cause a slowdown. Why?

Conditional branching is when code execution forks into two or more possible paths based on statements, such as `if`, `else`, and `switch`. 

> To achieve high performance, modern processors are [pipelined](https://en.wikipedia.org/wiki/Instruction_pipeline). They consist of multiple parts that each partially process an instruction, feed their results to the next stage in the pipeline, and start working on the next instruction in the program. This design expects instructions to execute in a particular unchanging sequence. Conditional branch instructions make it impossible to know this sequence. So conditional branches can cause "stalls" in which the pipeline has to be restarted on a different part of the program. - [Wikipedia : Branch (computer science)](https://en.wikipedia.org/wiki/Branch_(computer_science))

When a modern processor encounters a branch, it can be optimal for it to evaluate both paths because it stalls to decide which path to take, once a decision is made the processor will select the result of the correct path and halt or discard the result of other paths.

Conditional branching is at the heart of what makes a computer different from other machines. Games necessarily run hundreds of conditional branches every frame to produces different output based on user input. But branching should be avoided in fragment shader code when possible, since it may be run thousands or even millions of times each frame.
