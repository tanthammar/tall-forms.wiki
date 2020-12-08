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

### 1. Support `@apply` with complex classes for Tailwind v1.x
If you are on Tailwind 1.x you need to add support for `@apply` with complex classes, 
including responsive and pseudo-class variants. 

This will be available under a feature flag in Tailwind 1.x until it becomes 
the **_default in Tailwind 2.0_**. [src](https://github.com/tailwindlabs/tailwindcss/pull/2159)

Adding this to `tailwind.config.js` means that you can use complex classes like `:hover`, :`sm` and `:focus` with `@apply`
```js 
// tailwind.config.js
module.exports = {
  experimental: {
    applyComplexClasses: true,
  },
}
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

## Next step -> [setup Laravel Mix](../wiki/Laravel-Mix)