An [addon](https://en.wikipedia.org/wiki/Plug-in_(computing)) is software that adds functionality to an existing software system.

## Using Addons with q5.js

q5 is compatible with popular p5.js Addon Libraries, such as p5.sound, ml5.js, and [q5play](https://q5play.org/).

To use addons, simply load them after q5.js:

```html
<script type="module" src="https://q5js.org/q5.js"></script>

<!-- load addons after q5 -->

<script type="importmap">
  { "imports": {
    "box2d3-wasm": "https://q5play.org/Box2D.deluxe.mjs"
  } }
</script>
<script type="module" src="https://q5play.org/q5play.js"></script>
```

## Developing Addons for q5.js

Consider as a first step, posting your idea for an addon in the #dev channel of the q5 Discord Server. Check if other people would be interested in using it. For your addon to be featured on q5js.org, it needs to have broad appeal and good documentation.

### q5's Addon System

Here's a simple example of how to add a lifecycle hook to q5 that runs before the user's `draw` function.

```js
/* addon.js */

Q5.addHook('predraw', function () {
  const $ = this;
  $.background('pink');
});

/* sketch.js */

function draw() {
  circle(mouseX, mouseY, 50);
}
```

There are 6 lifecycle hooks:

- "init"
- "presetup"
- "postsetup"
- "predraw"
- "postdraw"
- "remove"

"init" hooks run when a new instance of q5 is created.

Note that inside a hook function `this`  is the instance of q5 and `$` is a shortcut for it. You can attach your module's user facing functions, Objects, and classes to it in an "init" hook.

When global mode is enabled, all q5 instance variables are made available in the global scope (`window`). If you'd like to keep a q5 instance property private, not accessible in the global scope, prefix its name with an underscore.

### Supporting both q5 and p5

q5 can load addons made for p5 because it supports `p5.registerAddon` from v2 and `p5.prototype.registerMethod` from v1. q5 also adds `p5` to the global scope as an alias for `Q5`.

### Proxy

In q5 an input param, `q`, is passed to lifecycle hook functions. Note that this feature is not available in p5.

`q` is a JS [Proxy](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Proxy) between the q5 instance and copies of non-Object properties in the global scope (if global mode is enabled). It's faster than the getter/setters that p5 uses for properties set on `window`. For example, `q.frameCount++` updates the frame count number stored in `$.frameCount` and `window.frameCount` literally. For best performance, your addon should only use `q` to update the value of non-Objects.
