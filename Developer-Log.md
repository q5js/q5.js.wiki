## Optimizing Performance in JavaScript : July 23, 2024

WebGPU rendering is so fast that seemingly insignificant differences in JS code can make a difference in render time.

I care about performance in q5 because I'm especially interested in real time rendering of interactive art and games. The better the performance of q5, the more accessible it can be to users with cheaper hardware.

I used Chrome's Dev Tools for Performance testing and let it record for ~5 seconds each test. ChatGPT provided helpful advice and explanations of performance differences.

### Avoid branching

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

Code branching is when code execution forks into two or more possible paths based on conditional statements, such as `if`, `else`, and `switch`. When the CPU or GPU encounters a branch, it may evaluate both paths anyway because otherwise it'd need to stop to decide which path to take, which can lead to reduced parallel processing speed.

### Use local variables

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

Why? Accessing local variables is very fast because they're stored in the function's stack frame and can be accessed directly. Accessing properties of an object involves more overhead because the JavaScript engine needs to look up the property in the object's prototype chain.

Storing a local variable reference to the object property is beneficial if the property is going to be accessed very frequently.

```js
let drawStack = $.drawStack;
```

This little change brought scripting usage down from 14% to 10%!
