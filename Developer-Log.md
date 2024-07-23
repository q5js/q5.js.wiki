## Optimizing Performance in JavaScript : July 23, 2024

WebGPU rendering is so fast that seemingly insignificant differences in JS code can make a sizable difference in render time.

I care about performance in q5 because I'm especially interested in supporting real time rendering of interactive art and games. The better the performance of q5, the more accessible it can be to users with cheaper hardware.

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
