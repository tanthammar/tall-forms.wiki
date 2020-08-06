# Make fresh Laravel project

    laravel new ProjectName


# Config `.env` and setup a database


# Install TALL-stack
    composer require livewire/livewire laravel-frontend-presets/tall

### with Auth
    php artisan ui tall --auth

### without Auth
    php artisan ui tall

# Install js
    npm install
    npm run dev

# Migrate
````
php artisan migrate
````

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

# Install BladeUI icons


