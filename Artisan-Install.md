### Easy preset installation, both Laravel 7 & 8
* The package has an artisan command for easy installation in a fresh project.
* It covers all the steps in a "Manual installation" (see sidebar). 
* It works for both Laravel 7 and 8 (with and without Jetstream).



### Requirements
* Backup your project before running this command.
* If you use git, it will `exec()` a `git commit` before and after installation.
* The command assumes that you already installed Laravel and Livewire and did `npm install`.
* Make sure you installed Livewire >=v2 correctly.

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
npm run dev
```

### Next step -> [Create Form](../wiki/Create-Form)