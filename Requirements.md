### Requirements
- php ^7.4|^8.0
- [Laravel Framework 7|8](https://laravel.com/docs/)
- [Laravel Livewire >= v2.3.5](https://laravel-livewire.com/docs/installation/).
- [Alpine.js >= v2.8.2](https://github.com/alpinejs/alpine).
- [Tailwind CSS ^1.8|^1.9|^2.x](https://tailwindcss.com/) + [Form plugin (if TW 1.*)](https://tailwindcss-custom-forms.netlify.app/) or [Tailwind UI](https://tailwindui.com/).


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