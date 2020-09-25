# Install BladeUI icons

```
php artisan config:clear
```
```
composer require blade-ui-kit/blade-icons
```
```
php artisan vendor:publish --tag=blade-icons
```

### Create a `svg-icon` class and add it to `app.scss` 
By default svg icons looks really bad, you have to make a class to style them properly.
This is my version that I use in all my projects.

app.scss
```css
// add it between @tailwind components; and @tailwind utilities;

@tailwind components;
/**
 * Here you would add any of your custom component classes;
 */
.svg-icon {
  @apply inline-flex align-middle overflow-visible;
  fill: currentColor;
  font-size: inherit;
  margin-top: -0.1rem;
}
@tailwind utilities;
```
After editing the tailwind configs, don't forget to compile your css.
```
npm run dev
```
Add the default `svg-icon` class to `config/blade-icons.php` and uncomment the `default` icon set in `config/blade-icons.php`

This is how my config/blade-icons.php looks like:
```php
<?php
 return [
     'sets' => [
          'default' => [
              'path' => 'resources/svg',
              'prefix' => 'icon',
              'class' => '',
          ],
     ],
     'class' => 'svg-icon',
 ];
```

# Blade icons
Create the default svg icons needed for this package

If you are using **fontawesome** you will fiend that the names of the svg files are named exactly as below, so you can copy them directly from the regular, solid or light folder (if you are using fontawesome pro)

`resources/svg/`
- arrow-down
- arrow-up
- plus-circle
- trash-alt
- upload

If you want to use the file-upload field
- file-svg
- file-alt
- file-archive
- file-audio
- file-image
- file-video
- file-pdf
- file-word
- file-excel
- file-powerpoint
- file-alt
- file-code
- file

### Tip when using blade icons
ALWAYS add a width and height class. The default svg-icon class we just created does not cover sizing.
Example: 
```blade
@svg('arrow-up', 'h-4 w-4')
```

### Icon path
In my project I use fontawesome pro and I like the `light` icons. 
To make it easy to read the code I keep the fontawesome folder structure, 
so I created a `light` folder in `resources/svg` where I copied all icons for this package. 
All example code in this wiki and in the config file are therefore based on this setup. 
You will have to update the config file if you want another folder structure.

With my setup I would include the arrow-up icon like this.
```blade
@svg('light/arrow-up', 'h-4 w-4')
```

Config options related to icon paths:
```
    //icons
    'arrow-up-icon' => 'light/arrow-up', //used as @svg('light/arrow-up', 'classes')
    'arrow-down-icon' => 'light/arrow-down',
    'trash-icon' => 'light/trash-alt',
    'plus-icon' => 'light/plus-circle',
    'file-icon' => 'light/', //used as @svg('light/{$mime_type}', 'classes')
    'file-upload' => 'light/upload', //prefix icon for file upload field
```