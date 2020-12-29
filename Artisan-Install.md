### Easy preset installation, both Laravel 7 & 8
* The package has an artisan command for easy installation in a fresh project.
* It covers all the steps in a "Manual installation" (see sidebar). 
* It works for both Laravel 7 and 8 (tested w Jetstream & Breeze).



# Preparations
* Install Laravel
* Install Laravel Livewire 2.3.5 and AlpineJS
* Add `@stack('styles')` after `@livewireStyles` and `@stack('scripts')` after `@livewireScripts`, 
to your `resources/views/layouts/app.blade.php` file.
* Backup your project before running this command.
* If you use git, it will `exec()` a `git commi^t` before and after installation.


### Installing this package via composer:
```
composer require tanthammar/tall-forms
```

### The artisan command alters the following files:
* tailwind.config.js
* webpack.mix.js
* custom.css/scss
* app.css/scss
* views/components/pages/default.blade.php

-------------

Run this command and **answer the questions** in the terminal window.
```
php artisan make:tall-forms-installation
```

When installation is complete, compile your css/js
```
npm install && npm run dev
```

### If you want to use Laravel Mix 6 
see [Laravel Mix 6 + TW2 Upgrade](../wiki/Laravel-Mix-6-Tailwind-2-Upgrade-guide) AFTER doing everything mentioned on this page.

### Next step -> [Create Form](../wiki/Create-Form)