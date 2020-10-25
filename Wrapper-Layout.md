# Wrap your forms with a layout
You can create a default view with a layout to wrap your form with. 
The layout can be placed anywhere in your project. 
You can define a default layout in the config file, or dynamically in your forms `mount()` method.

### Livewire routes – Full-Page components [v2 docs->](https://laravel-livewire.com/docs/2.x/rendering-components#page-components)
The wrapper layout is extremely useful if you want to use routes to load a Livewire full-page component.
Example
```php
Route::get('/user/{user?}', UserForm::class);
```

### Form component parameters
- bool `$wrapWithView`
    - **default** = `true`
- string `$wrapViewPath`
    - **default** = `config('tall-forms.wrap-view-path')`
    - used as `@include($wrapViewPath)`
    
### Configuration
You can set a default layout in the `config/tall-forms.php` file. This is the default setting.
```
'wrap-view-path' => 'tall-forms::wrapper-layout',
```

# Example setup
### `resources/views/layouts/app.blade.php`
When loading full-page components via routes, 
Livewire expects an `app.blade.php` file in your layouts directory with `{{$slot}}`. 
_(You can pass another layout see the Livewire main docs)_ 

_**This example assumes you already have an `app.blade.php `file with a `{{$slot}}` and Livewire correctly installed.**_



### 1. Create a default blade component for your layout
#### `resources/views/components/pages/default.blade.php`

This is your page design file. It will be used to wrap your forms. You will want to add:
- `$slot` for the `$formTitle`
- default `$slot`, where your form will be rendered

#### Requirements
Your view file must contain:
```blade
@include('tall-forms::form')
```

Here is an example of a very, very simple page layout:

`resources/views/components/pages/default.blade.php`
```html
<div class="parent grid">
    <header class="bg-white border-b-2 p-8"><h1>{{ $title ?? 'No Title' }}</h1></header>
    <div class="left-sidebar p-8 bg-indigo-800 text-white border-r-2">Left Sidebar</div>
    <main class="p-8 bg-gray-100 w-full">
        {{ $slot }}
    </main>
    <div class="right-sidebar p-8 bg-indigo-800 text-white border-l-2">Right Sidebar</div>
    <footer class="bg-white p-8 text-center border-t-2">Footer</footer>
    <x-tall-notification />
</div>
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
``` 

### 2. Create a view for the form component
#### `resources/views/wrapper-layout.blade.php`
You can override the default view by creating `wrapper-layout.blade.php` in `resources/views/`.
Based on this example the view could look like this:
```blade
<x-pages.default :title="$formTitle">
    <div class="px-6 sm:px-0">
        @include('tall-forms::form')
    </div>
</x-pages.default>
```
If you name your file or use a different path you can update the `config-file`:
```
//A Laravel 7 blade component to wrap your form if $wrapWithView = true, see documentation
'wrap-view-path' => 'path.and-name-to-your-blade-file',
```
Or you can dynamically set it in the forms `mount()` method
```php
$this->wrapViewPath = 'path.and-name-to-your-blade-file';
```

