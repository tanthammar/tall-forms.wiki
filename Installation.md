# Installation

Make sure you installed Livewire >=v2 correctly.

Installing this package via composer:

    composer require tanthammar/tall-forms
    

You'll need to add `@stack('scripts')` and `@stack('styles')`, blade directives to your `resources/views/layouts/app.blade.php` file:
```blade
<head>
    <!-- Styles -->
    <link href="{{ asset('css/app.css') }}" rel="stylesheet">
    @livewireStyles
    {{-- Positioning the styles directive, is based on weather you want to override app.css and/or livewireStyles --}}
    @stack('styles')
</head>
    
<body>
    <!-- Scripts -->
    <script src="{{ asset('js/app.js') }}"></script>
    @livewireScripts
    {{-- stack scripts AFTER livewireScripts --}}
    @stack('scripts')
</body>
```

# Publishing the config file (Recommended):
```
php artisan vendor:publish --tag=tall-form-config
```
# Publishing the form view files (NOT Recommended):
If you publish the views you are on your own, 
and it will be hard to maintain them to match this package frequent updates.

- Most styling can be customized in the theme css

- Each field has a lot of styling options that hopefully covers your needs, 
if not - please create a feature or PR. 

- Every field also has a blade component class you can extend or replace.

If you still decide to publish the views it would be a good idea to watch this package for changes.
```
php artisan vendor:publish --tag=tall-form-views
```
