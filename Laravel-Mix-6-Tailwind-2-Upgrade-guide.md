# Requirements
* This guide assumes you're using css (not sass)
* Existing project with tall-forms already installed.
* Tailwind 2.x installed.
* Laravel mix 5.x installed
* `package.json` dependencies are compatible with webpack 5 and/or PostCSS 8.

### 1. update `package.json`
```json
    "scripts": {
        "dev": "npm run development",
        "development": "mix",
        "watch": "mix watch",
        "watch-poll": "mix watch -- --watch-options-poll=1000",
        "hot": "mix watch --hot",
        "prod": "npm run production",
        "production": "mix --production"
    },
```

### 2. Install Laravel Mix 6 and Tailwind 2
You will upgrade to the PostCSS 8 compatible version of Tailwind
```
npm install laravel-mix tailwindcss@latest postcss-import postcss-nesting autoprefixer@latest --save-dev
```
I have tested with these versions
```json
"autoprefixer": "^10.1.0",
"laravel-mix": "^6.0.5",
"postcss-import": "^12.0.1",
"postcss-nesting": "^7.0.1",
"tailwindcss": "^2.0.2",
```

### 3. Update `webpack.mix.js`
```js
const mix = require('laravel-mix');
const cssNesting = require('postcss-nesting');

mix.js('resources/js/app.js', 'public/js')
    .postCss('resources/css/app.css', 'public/css', [
        require('postcss-import'),
        cssNesting(),
        require('tailwindcss'),
        //autoprefix is automatic w Laravel Mix 6
    ]);

if (mix.inProduction()) {
    mix.version();
}

```

### 4. Test that you can compile your css

```
npm run dev 
```
If you run into issues with production mode check that you're on tall-forms >= v7.3.3. See [#55](https://github.com/tanthammar/tall-forms/issues/55)
```
npm run prod 
```

### Read more on [Laravel Mix official upgrade guide ->](https://laravel-mix.com/docs/6.0/upgrade)