--------------
# CSS, add support for nested css
If you don't use Sass (Laravel 8), you must add support for nested css.
Otherwise, you won't be able to use the form theme.
```
npm install postcss-nesting
```

```
npm install postcss-import
```

### webpack.mix.js for **Laravel 8 (css)**
```js
const mix = require('laravel-mix');
const cssNesting = require('postcss-nesting'); //add this

mix.js('resources/js/app.js', 'public/js')
    .postCss('resources/css/app.css', 'public/css', [
        require('postcss-import'),
        cssNesting(), //and this
        require('tailwindcss'),
    ])
    .webpackConfig(require('./webpack.config'));
```

### webpack.mix.js for **Laravel 7 (sass)**
```js
const mix = require('laravel-mix');
const tailwindcss = require('tailwindcss');

mix.js('resources/js/app.js', 'public/js')
    .sass('resources/sass/app.scss', 'public/css')
    .options({
        processCssUrls: false,
        postCss: [ tailwindcss('./tailwind.config.js') ],
    });

```