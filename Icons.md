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

### Create a `svg-icon` class and add it to `app.scss` or `custom.css` [see Tailwind Config](../wiki/Tailwind-Config)
By default svg icons looks really bad, you have to make a class to style them properly.
This is my version that I use in all my projects.

```css
.svg-icon {
  @apply inline-flex align-middle overflow-visible;
  fill: currentColor;
  font-size: inherit;
  margin-top: -0.1rem;
}
```
Don't forget to compile your css.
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

# Required Icons
- Publish the default svg icons needed for this package.
- They will be published to `resources/svg/tall-forms`
- Customize the icons by replacing the files, or, by changing the path in the `config/tall-forms` file
```
php artisan vendor:publish --tag=tall-form-icons
```


#Tips
**ALWAYS** add a width and height class. The default svg-icon class we just created does not cover sizing.
Example: 
```blade
@svg('arrow-up', 'h-4 w-4')
```

### Custom icon path example
In my project I use fontawesome pro and I like the `light` icons. 
To make it easy to read the code I keep the fontawesome folder structure, 
so I created a `light` folder in `resources/svg` where I copied all icons for this package. 
Many of the examples in this wiki are therefore based on that setup. 

With that folder structure, I would include the "arrow-up" icon like this.
```blade
@svg('light/arrow-up', 'h-4 w-4')
```