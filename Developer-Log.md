## q5 WebGPU now supports transformations and color blending! : September 5, 2024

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
