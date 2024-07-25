> Every major open-source project has its own style guide: a set of conventions (sometimes arbitrary) about how to write code for that project. It's much easier to understand a large codebase when it has a consistent style. “Style” covers a lot of ground, from "use camelCase for variable names" (aesthetic) to "never use global variables" (functional). - [Google Style Guides](https://google.github.io/styleguide/)

Code is a language art that can be subjectively judged by its effectiveness at communicating its functionality to humans. Code can also be objectively measured by its performance. Since JavaScript is served over a network, size is a factor as well.

Therefore, the q5 team strives to balance code readability with brevity and performance!

## Principles

[Keep it Simple!](https://en.wikipedia.org/wiki/KISS_principle) Usually the best, simplest solution to a problem is not immediately obvious.

Good enough isn't good enough! We strive for excellence when developing q5. Often during development you can start with some code that "just works" and iterate on it until you find a more perfect solution through experimentation.

[Don't Repeat Yourself!](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) keep code concise through reasonable use of abstractions instead of duplication.

## Styles

- Use standard `for` or `for..of` loops instead of `Array.forEach` (slow)