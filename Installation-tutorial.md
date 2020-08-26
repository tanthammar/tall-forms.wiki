---------------------
---------------------

# Livewire v2 - the future of this package!
**2020-08-27**
I just finished watching Calebs talk about Livewire v2 on Laracon Online. It had some exciting news!
This note is just to let you know that the next major upgrade of this package will be rewritten to support the new version of Livewire.

Until then, there will be no new field types introduced for the current version of this package, only bugfixes.
When Livewire v2 comes out, I will release the upgrade of this package.

There cannot promise there will be no refactoring of your current components - but I will try to keep it to a minimum and hope you'll appreciate the changes because of the better code quality and performance.

Please open an issue if you have any questions so we can discuss ideas of improvements.
Also appreciate anyone who wants to help out with refactoring.


Happy coding//Tina

-----------------------
-----------------------


# Make fresh Laravel project

    laravel new ProjectName


# Config `.env` and setup a database


# Install TALL-stack
    composer require laravel-frontend-presets/tall

### with Auth
    php artisan ui tall --auth

### without Auth
    php artisan ui tall

# Install js
    npm install
    npm run dev

# (optional)Delete the tall-stack presets
You can remove the tall-stack preset package after you completed the installation.
```
composer remove laravel-frontend-presets/tall
```

# Migrate
````
php artisan migrate
````

# Install @pushonce
This package requires a blade @pushonce directive. You can create your own or install this package. Apart from @pushonce it comes with many useful blade directives [link to package](composer require appstract/laravel-blade-directives)

``` 
composer require appstract/laravel-blade-directives
```

# Install Tailwind
### Tailwind UI licence - [follow these instructions ->](https://tailwindui.com/documentation)
###      **OR** 
### Install Tailwind form plugin
The form plugin is included in TailwindUI so you do not need to install if you own a TailwindUI license.
1. install the plugin
```
    npm install @tailwindcss/custom-forms --save-dev
```
2. Add it to your `tailwind.config.js` file:
```js
// tailwind.config.js
module.exports = {
  // ...
  plugins: [
    require('@tailwindcss/custom-forms')
  ]
}
```
3. Add this for purge css to `tailwind.config.js`
This is a slightly extended version of the default purge-css settings. It covers the col-span field option in this package.
```js
options: {
    defaultExtractor: (content) => content.match(/[^<>"'`\s]*[^<>"'`\s:]/g) || [],
    whitelistPatterns: [/-active$/, /-enter$/, /-leave-to$/, /show$/, /^sm:col-span-/],
},
```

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
### Uncomment the `default` icon set in `config/blade-icons.php`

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

### Optional css: 
Here are some additional classes I find improves the styling. Add them to `app.scss` 
```css
input, select, textarea, button, div, a {
    &:focus, &:active, &:hover {
        outline: none;
    }
}
input.error, select.error, textarea.error {
  @apply border-red-300 text-red-900;
}
.form-label {
  @apply block text-sm font-medium leading-5 text-gray-500;
}
input.error:focus, select.error:focus, textarea.error:focus {
  @apply border-red-300 shadow-outline-red;
}

p.error {
  @apply text-sm leading-4 text-red-600;
}
p.help {
  @apply text-xs leading-4 text-gray-500;
}
/* honeypot field class */
.nosy {
  position: absolute;
  opacity: 0;
}
```

### Compile css
```
npm run dev
```

### Add the default `svg-icon` class to `config/blade-icons.php`
```
    /*
    |--------------------------------------------------------------------------
    | Default Class
    |--------------------------------------------------------------------------
    */

    'class' => 'svg-icon',
```



# Blade icons
Create the default svg icons needed for this package

If you are using **fontawesome** you will fiend that the names of the svg files are named exactly as below, so you can copy them directly from the regular, solid or light folder (if you are using fontawesome pro)

`resources/svg/`
- file-image
- file-audio
- file-video
- file-pdf
- file-word
- file-excel
- file-powerpoint
- file-alt
- file-code
- file-archive
- file
- arrow-up
- arrow-down
- trash-alt
- plus-circle
- upload

### Tip when using blade icons
ALWAYS add a width and height class. The default svg-icon class we just created does not cover sizing.
Example: 
```blade
@svg('arrow-up', 'h-4 w-4')
```

### Icon path
In my project I use fontawesome pro and I like the `light` icons. To make it easy to read the code I keep the fontawesome folder structure, so I created a `light` folder in `resources/svg` where I copied all icons for this package. All example code in this wiki and in the config file are therefore based on this setup. You will have to update the config file if you want another folder structure.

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
    'file-icon' => 'light/file-' //used as light/file-{$value['mime_type']}
```

# Install this package
```
composer require tanthammar/tall-forms
```
publish the config file
```
php artisan vendor:publish --tag=form-config
```

# Edit the `config/tall-forms` file
### The Nordtheme colors [Link to color palet](https://www.nordtheme.com/docs/colors-and-palettes)
Pay special attention to the **button component classes**
They use colors from the Nord theme. These colors **does not exist in Tailwind CSS by default**. 

If you like to install and use them add the following to your app.scss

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
### If you do not want to use the Nordtheme
Change these presets in the config file
```
    //button component classes
    'button-info' => 'text-white bg-frost-dimmed hover:bg-frost-blue focus:border-blue-700 focus:shadow-outline-blue active:bg-frost-dimmed',
    'button-positive' => 'text-white bg-aurora-green hover:bg-green-500 focus:border-green-600 focus:shadow-outline-green active:bg-aurora-green',
    'button-negative' => 'text-red-100 bg-aurora-red hover:bg-red-500 focus:border-red-600 focus:shadow-outline-red active:bg-aurora-red',
    'button-warning' => 'text-orange-100 bg-aurora-orange hover:bg-orange-600 focus:border-orange-700 focus:shadow-outline-orange active:bg-orange-700',
    'button-primary' => 'text-blue-100 bg-night-lighter hover:bg-night-dark focus:border-night-light focus:shadow-outline-blue active:bg-night-dark',
```

### compile css
If you added the Nordtheme colors don't forget to compile your css
```
npm run dev
```
# Define your `$spaLayout` for `$spaMode`
If you are going to use `Route::livewire()` with model binding and/or `spaMode` you have to create some blade files.

### 1.`resources/views/layouts/app.blade.php` for Route:livewire
`Route::livewire()` expects an `app.blade.php` file in your layouts directory with `@yield('content')`. _(You can pass another layout see the Livewire main docs)_ 
For this tutorial you already got a `base.blade.php` and a `app.blade.php` installed via the tall-stack preset package. Let's use them.**

**Add styles to the head** to `base.blade.php`
```html
<head>
...
@livewireStyles
@stack('styles') //place this after livewireStyles
...
</head>
```

**Add scripts** to `base.blade.php`
```html
    <body>
        @yield('body')

        <script src="{{ url(mix('js/app.js')) }}"></script>
        @livewireScripts
        @stack('scripts') //add this line
    </body>
```

### 2. Create a default page layout

$spaLayout = **`resources/views/components/pages/default.blade.php`**

This is your page design file. It will be used to wrap your forms. You will want to add:
- slot for the $formTitle
- default slot, where your form will be rendered

Here is an example of a very, very simple page layout:

`resources/views/components/pages/default.blade.php`
```html
@push('styles')
    <style>
        .parent { height: 100vh; grid-template: auto 1fr auto / auto 1fr auto }
        header { grid-column: 1 / 4; }
        .left-sidebar { grid-column: 1 / 2; }
        main { grid-column: 2 / 3; }
        .right-sidebar { grid-column: 3 / 4; }
        footer { grid-column: 1 / 4; }
    </style>
@endpush

<div class="parent grid">
    <header class="bg-white border-b-2 p-8"><h1>{{ $title ?? 'Form without title' }}</h1></header>
    <div class="left-sidebar p-8 bg-indigo-800 text-white border-r-2">Left Sidebar</div>
    <main class="p-8 bg-gray-100 w-full">
            {{ $slot }}
    </main>
    <div class="right-sidebar p-8 bg-indigo-800 text-white border-l-2">Right Sidebar</div>
    <footer class="bg-white p-8 text-center border-t-2">Footer — Tall-forms 2020</footer>

    {{-- if you want to use this package notification component --}}
    <x-tall-notification />
</div>

``` 

# Make a testform
### add a livewire route
```php
Route::livewire('/create/user', 'forms.create-user')->name('create-user');
```
Make command in terminal
```
php artisan make:tall-form createUser --model=User --action=create --modelspath
```
Edit `App\Http\Livewire\Forms\CreateUser`
```php
class createUser extends FormComponent
{
    public function mount()
    {
        //Gate::authorize()
        $this->fill([
            'formTitle' => 'Create User',
            'action' => 'create',
            'spaMode' => true, //wrap with x-pages.default or set prop $spaLayout to define a blade layout to wrap the form
            'showGoBack' => false, //or true
        ]);
        $this->mount_form();
    }


    public function create($form_data)
    {
        User::create($form_data);
    }

    public function fields()
    {
        return [
            Field::make('Name')->input()->rules('required'),
        ];
    }
}
```

# Open the form in your browser
Go to `http://yourtestproject.test/create/user` and you should see your form :)

If you made it all the way through this tutorial, please star this repo and promote it in social media. 
Please contribute with feature ideas, bug reports and pull requests!

Happy coding // Tina (Stockholm/Sweden)
