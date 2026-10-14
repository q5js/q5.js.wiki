Run `Lienzo` to start using q5 in Spanish!

```js
await Lienzo();
fondo('silver');

q5.dibujar = function () {
	circulo(ratonX, ratonY, aleatorio(55));
};
```

Inside `Lienzo`, q5 will automatically import the API translation file for Spanish.

## Contribute Translations

Take a look at how q5's translation files are structured:

https://github.com/q5js/q5.js/blob/main/locales/q5-es.js

You can use q5-es.js as a template for translating the q5 API to another language.
