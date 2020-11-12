# Install Tailwind - [Instructions](https://tailwindcss.com/docs/installation)
The default styling is based on Tailwindcss, TailwindUI is not required, but I urge you to get a license to support Adam for maintaining Tailwind.
### Install Tailwind UI - [follow these instructions ->](https://tailwindui.com/documentation)
###      **OR** 
### Install the Tailwind custom form plugin
The **custom form plugin is included in TailwindUI** so you do not need to install if you own a TailwindUI license.


Install the custom form plugin
```
    npm install @tailwindcss/custom-forms --save-dev
```
Add it to your `tailwind.config.js` file:
```js
// tailwind.config.js
module.exports = {
  // ...
  plugins: [
    require('@tailwindcss/custom-forms')
  ]
}
```

# Modify tailwind.config.js
### Modify the **purge-css** options in `tailwind.config.js`. 
- **purge, `content`:** Add this package path, and your own config file to make sure the classes aren't removed when purging the css.
- **purge, `options`:** This is a slightly extended version of the default purge-css settings. 
It covers things like `h-(screen-1.5)`
```js
    purge: {
        content: [
            //if Jetstream
            './vendor/laravel/jetstream/**/*.blade.php',
            './storage/framework/views/*.php',
            //endif Jetstream
            './app/**/*.php',
            './config/tall-forms.php', //your config for this package
            './vendor/tanthammar/tall-forms/**/*.php', //this package files
            './vendor/tanthammar/tall-forms-sponsors/**/*.php', //tall-forms sponsor fields
            './resources/**/*.html',
            './resources/**/*.js',
            './resources/**/*.jsx',
            './resources/**/*.ts',
            './resources/**/*.tsx',
            './resources/**/*.php',
            './resources/**/*.vue',
            './resources/**/*.twig',
        ],
        options: {
            defaultExtractor: (content) => content.match(/[^<>"'`\s]*[^<>"'`\s:]/g) || [],
            whitelistPatterns: [/-active$/, /-enter$/, /-leave-to$/, /show$/],
        },
    },
```

### OPTIONAL: Get rid of compiling errors
- Add `future: {}` to the top of the file, to prepare for future tailwind upgrades. 
- Remove this if you are unable to run `npm run prod`.
```js
module.exports = {
    future: {
        removeDeprecatedGapUtilities: true,
        purgeLayersByDefault: true,
    },
    purge: { ...
```

### Css needed for AlpineJS
Add this to your app.scss or app.css after `@tailwind components`
```css
/**
* For AlpineJS
 */
[x-cloak] {
    display: none;
}
```

--------------
# CSS, add support for nested css
If you don't use Sass (Laravel 8), you must add support for nested css.
Otherwise, you won't be able to use the form theme.
```
npm install postcss-nesting
```

webpack.mix.js
```js
const mix = require('laravel-mix');
const cssNesting = require('postcss-nesting'); //add this

mix.js('resources/js/app.js', 'public/js')
    .postCss('resources/css/app.css', 'public/css', [
        require('postcss-import'),
        cssNesting(),//and this
        require('tailwindcss'),
    ]);


```

# Optional css: 
- Here are some _optional_ classes I find improves the styling and **fixes an issue in Firefox**.
- Create `custom.css` in same folder as `app.css` and add these styles:
```css
/**
 * Remove the default box-shadow for invalid elements to prevent inputs in Livewire components showing with a red border by default in Firefox.
 * Src: https://github.com/laravel-frontend-presets/tall/issues/7
 */
input:invalid, textarea:invalid, select:invalid {
    box-shadow: none;
}
input, select, textarea, button, div, a {
    &:focus, &:active, &:hover {
        outline: none;
    }
}

```

### Import the custom.css in app.css or app.scss
```css
@import 'tailwindcss/base';
@import 'tailwindcss/components';
@import 'custom';
@import 'tailwindcss/utilities';

```

### compile css
After editing the tailwind configs, don't forget to compile your css.
```
npm run dev
```

# [Next -> install the form theme](../wiki/Theme)