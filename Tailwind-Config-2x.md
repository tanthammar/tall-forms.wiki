# Install Tailwind
The default styling is based on Tailwindcss, TailwindUI is not required, 
but I urge you to get a license to support Adam for maintaining Tailwind. 
[Read more on tailwindcss.com ->](https://tailwindcss.com/docs/installation)

### Install required plugins
I am using the PostCSS 7 compatible version of Tailwind as long as 
Laravel Breeze and Jetstream uses it in its preset. [Read more in TailWind docs ->](https://tailwindcss.com/docs/installation#post-css-7-compatibility-build)

```
npm install tailwindcss@npm:@tailwindcss/postcss7-compat @tailwindcss/forms @tailwindcss/typography @tailwindcss/aspect-ratio --save-dev
```
Add the plugins to your `tailwind.config.js` file:
```js
// tailwind.config.js
module.exports = {
  // ...
  plugins: [
    require('@tailwindcss/forms'),
    require('@tailwindcss/typography'),
    require('@tailwindcss/aspect-ratio'),
  ]
}
```

### Modify the **purge-css** options in `tailwind.config.js`
- **purge, `content`:** Add this package path, and your own config file to make sure the classes aren't removed when purging the css.
- **purge, `options`:** This is a slightly extended version of the default purge-css settings. 
- **color**, the `Teal` colors from Tailwind 1.x
It covers things like `h-(screen-1.5)`
```js
    purge: {
        content: [
            './app/**/*.php',
            //if Jetstream
            './vendor/laravel/jetstream/**/*.blade.php',
            //if Jetstream or Breeze
            './storage/framework/views/*.php',
            //endif Jetstream or Breeze
            // Tall-forms start
            './config/tall-forms.php',
            './vendor/tanthammar/tall-forms/**/*.php',
            './vendor/tanthammar/tall-forms-sponsors/**/*.php',
            // Tall-forms end
            // Add the file formats applicable to your project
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
            safeList: [/-active$/, /-enter$/, /-leave-to$/, /show$/],
        },
    },
    theme: {
        extend: {
            colors: {
                //missing TWv1x colors
                teal: {
                    100: '#e6fffa',
                        200: '#b2f5ea',
                        300: '#81e6d9',
                        400: '#4fd1c5',
                        500: '#38b2ac',
                        DEFAULT: '#38b2ac',
                        600: '#319795',
                        700: '#2c7a7b',
                        800: '#285e61',
                        900: '#234e52',
                },
            },
        },
    },
```

### Deprecated classes in Tailwind 2.0
Some classnames that are used by this package were removed in Tailwind 2.0. They are added to the 2.x theme for backward compatibility. you can continue using them just as in Tailwind 1.0

The 2.x tall-theme.css contains: 
* `form-*` classes from the former tailwind `custom-forms` plugin.
* all the `Teal` colors from Tailwind 1.x
* `shadow-xs` class from Tailwind 1.x

### If you want to use Laravel Mix 6 and postCSS 7 version of Tailwind
see [Laravel Mix 6 + TW2 Upgrade](../wiki/Laravel-Mix-6-Tailwind-2-Upgrade-guide) AFTER doing everything mentioned on this page.

## Next step -> [setup Laravel Mix](../wiki/Laravel-Mix)