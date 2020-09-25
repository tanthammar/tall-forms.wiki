# Install Tailwind - [Instructions](https://tailwindcss.com/docs/installation)
The default styling is based on an installation of TailwindUI. You'll have to adjust the components and config if you use a standard Tailwindcss installation.
### Install Tailwind UI - [follow these instructions ->](https://tailwindui.com/documentation)
###      **OR** 
### Install the Tailwind form plugin
The form plugin is included in TailwindUI so you do not need to install if you own a TailwindUI license.
Install the plugin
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

### Modify tailwind.config.js
Modify the **purge-css** options in `tailwind.config.js`. 

#### purge, content:
Add this package path, and your own config file to make sure the classes aren't removed when purging the css.

#### purge, options:
This is a slightly extended version of the default purge-css settings. 
It covers things like `h-(screen-1.5)`
```js
    purge: {
        content: [
            './app/**/*.php',
            './config/tall-forms.php', //your config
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


### Nord theme colors [Link to color palet](https://www.nordtheme.com/docs/colors-and-palettes)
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

```css
[x-cloak] {
    display: none;
}
```

### Optional css: 
Here are some additional classes I find improves the styling. Add them to your `app.scss`.
```css
@tailwind base;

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

### compile css
After editing the tailwind configs, don't forget to compile your css.
```
npm run dev
```