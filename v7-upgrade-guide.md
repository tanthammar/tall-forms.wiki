# You can use this version with both Tailwind 1.0 and Tailwind 2.0
You don't have to publish the new theme. There are two theme publish commands, use the one that matches your Tailwind version.

# Breaking changes
* There are no breaking changes, except that the default `vendor:publish` commands publishes <br>Tailwind 2.0 stubs instead of Tailwind 1.0. (There are separate publish commands for both versions)
* **_IMPORTANT_** **_Using the new theme, doesn't make the rest of your app compatible with Tailwind 2.0_**. Follow the instructions in [the official Tailwind upgrade guide](https://tailwindcss.com/docs/upgrading-to-v2) to upgrade the rest of your app.

# Upgrade instructions
* Upgrade your app to Tailwind 2.0
    * Follow the instructions in [the official Tailwind upgrade guide](https://tailwindcss.com/docs/upgrading-to-v2)
    * Read the ["_Manual Installation/Tailwind 2x Config_"](../wiki/Tailwind-Config-2x) and ["_Manual Installation/Laravel Mix_"](../wiki/Laravel-Mix), for tips on required plugins and `webpack.mix.js` examples.
* Backup your `tall-forms.css`. Publish the Tailwind 2.0 theme with `php artisan vendor:publish --tag=tall-form-theme-css`

# New
* Tailwind 2.0 tall-theme.css
* New `vendor:publish` commands have been added for Tailwind 1.0 and 2.0 stubs.
* The `make:tall-forms-installation` has been updated to support Tailwind 2.0, + tested on Laravel 8 with/without Jetstream and Breeze
* Tailwind 1.0 "Orange" color is added to the new Tailwind 2.0 theme for backward compatibility.
* Tailwind custom-forms plugin classes (form-input, form-select...) are added to the Tailwind 2.0 theme for backward compatibility.
* The new theme has some modifications regarding the styling of inputs. (see, tall-theme.css)
* Watch the screen casts on the [TallForms Youtube channel](https://youtu.be/Id9YNcP-UYM), for a detailed walk-through.
* The 2.0 theme contains: 
    * all the deprecated `form-*`classes.
    * all the `Teal` colors from Tailwind 1.x
    * `shadow-xs` class
    * you can continue using them just as in Tailwind 1.0



