**p5**'s [instance mode][] enables multiple sketches to run on one page. To avoid needing to preface every p5 function with `p.` you can use a JS [with statement][]. This works with `Q5` as well.

```js
let sketch = (p) => {
	with (p) {
		p.setup = () => {
			createCanvas(400, 400);
		};
		p.draw = () => {
			background(100);
		};
	}
};

let myp5 = new p5(sketch);
```

**q5** introduces "namespace" mode, in addition to the global and instance modes. You can call the namespace variable whatever you like.

```js
let q = new Q5('namespace');

with (q) {
	q.setup = () => {
		createCanvas(400, 400);
	};
	q.draw = () => {
		background(100);
	};
}
```

[instance mode]: https://archive.p5js.org/examples/instance-mode-instantiation.html
[with statement]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/with