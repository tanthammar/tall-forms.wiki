# Wait a week before installing.
I am making a total rewrite of this package to support Livewire v2

# See the [Tutorial page](https://github.com/tanthammar/tall-forms/wiki/Installation-tutorial) for all installation options.

### Requirements

- Make sure you've [installed Laravel Livewire](https://laravel-livewire.com/docs/installation/).
- Install [Tailwind UI](https://tailwindui.com/) or [Tailwind CSS](https://tailwindcss.com/) + [Form plugin](https://tailwindcss-custom-forms.netlify.app/). Observe that all of the components in Tailwind UI are designed for **Tailwind CSS >= v1.8**
- **Optional**
    - This package uses [Blade UI kit - blade-icons](https://github.com/blade-ui-kit/blade-icons). Follow the package installation instructions. **Alternative:** If you do not want to use the blade-icons package you can publish the form views and change the icons to your liking.
- Your project needs a `@pushonce` Blade directive. (It is currently used for the fileupload field, but more fields are coming with scripts that should only be loaded once.) You can create your own directive, or install this package: [Appstract Laravel Blade Directives](https://github.com/appstract/laravel-blade-directives)

# Installation
Installing this package via composer:

    composer require tanthammar/tall-forms
    

You'll need to add `@stack('scripts')`, `@livewireScripts`, and `@livewireStyles` blade directives to your `resources/views/layouts/app.blade.php` file:
```php
    <!-- Styles -->
    <link href="{{ asset('css/app.css') }}" rel="stylesheet">
    @livewireStyles
    
    ...

    <!-- Scripts -->
    <script src="{{ asset('js/app.js') }}"></script>
    @livewireScripts
    @stack('scripts')
```

### tailwind.config.js
Modify the purge-css options in `tailwind.config.js`. This is a slightly extended version of the default purge-css settings. It covers the col-span field option in this package.
```js
options: {
    defaultExtractor: (content) => content.match(/[^<>"'`\s]*[^<>"'`\s:]/g) || [],
    whitelistPatterns: [/-active$/, /-enter$/, /-leave-to$/, /show$/, /^sm:col-span-/],
},
```