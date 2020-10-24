# Install Tailwind - [Instructions](https://tailwindcss.com/docs/installation)
The default styling is based on an installation of TailwindUI. You'll have to adjust the components and config if you use a standard Tailwindcss installation.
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


### Nord theme colors [Link to color palette](https://www.nordtheme.com/docs/colors-and-palettes)
I made this package for a project that uses the Nord theme.
* **If you don't want the Nord theme:** 
_All Nord theme colors are replaceable in the config file_, publish it and find "night", "snow", "frost" and "aurora". Pay special attention to the button component classes.

If you want to use the Nord theme colors you'll have to add them to the `tailwind.config.js`

```js
// module.exports = {
//     theme: {
//         extend: {
//             fontFamily: {
//                 sans: ['Inter var', ...defaultTheme.fontFamily.sans],
//             },
            colors: {
                night: {
                    darkest: '#2E3440',
                    dark: '#3B4252',
                    light: '#434C5E',
                    lighter: '#4C566A',
                },
                snow: {
                    dark: '#D8DEE9',
                    medium: '#E5E9F0',
                    light: '#ECEFF4',
                },
                frost: {
                    green: '#8FBCBB',
                    mint: '#88C0D0',
                    dimmed: '#81A1C1',
                    blue: '#5E81AC',
                },
                aurora: {
                    red: '#BF616A',
                    orange: '#D08770',
                    yellow: '#EBCB8B',
                    green: '#A3BE8C',
                    pink: '#B48EAD',
                },
            },
        },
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

# Optional css: 

## Laravel 7 (Laravel 8 further down the page)
- Here are some additional classes I find improves the styling. 
- (uses sass) Add these styles to your `app.scss`.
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


--------------
# Laravel 8 
- Here are some additional classes I find improves the styling. 
- (does not use sass anymore) Add support for nested css.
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
Create `custom.css` in same folder as `app.css` and add these styles:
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

import the custom.css in app.css
```css
@import 'tailwindcss/base';
@import 'tailwindcss/components';
@import 'custom';
@import 'tailwindcss/utilities';

```

End instructions for Laravel 8
--------------------

### compile css
After editing the tailwind configs, don't forget to compile your css.
```
npm run dev
```

# [Next -> install the form theme](../wiki/Theme)