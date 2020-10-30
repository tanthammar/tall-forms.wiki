# Wrap your forms with a layout
- You can create a default view to wrap your forms with. 
- The layout can be placed anywhere in your project. 
- You define your default layout in the config file, or dynamically in your forms `mount()` method.
- _**IMPORTANT: Your view must contain `@include('tall-forms::form')`**_

### Form component parameters
- bool `$wrapWithView`
    - **default** = `true`
- string `$wrapViewPath`
    - **default** = `config('tall-forms.wrap-view-path')`
    - used as `@include($wrapViewPath)`
    
### Disable wrapper view
```php
public function mount()
{
    $this->wrapWithView = false;
}
```

### Override your default view
You can override your default wrapper on individual form components via the `mount()` method
```php
public function mount()
{
    $this->wrapWithView = true;
    $this->wrapViewPath = 'path.and-name-to-your-blade-view';
}
```

# Setup example

## 1. Create a wrapper view
- Example path: `resources/views/tall-form-wrapper-layout.blade.php`
- the view **_must_** contain `@include('tall-forms::form')`

### Example wrapper view for Laravel 8 with Jetstream
This is for the `guest` layout - **no login**
```blade
<x-guest-layout>
    <div class="bg-white shadow">
        <div class="max-w-7xl mx-auto py-6 px-4 sm:px-6 lg:px-8">
            <h2 class="font-semibold text-xl text-gray-800 leading-tight">
                {{ $formTitle ?? null }}
            </h2>
        </div>
    </div>
    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="bg-white overflow-hidden shadow-xl sm:rounded-lg">
                @include('tall-forms::form')
            </div>
        </div>
    </div>
</x-guest-layout>
```

This is for the `app` layout - **requires login**
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-semibold text-xl text-gray-800 leading-tight">
            {{ $formTitle ?? null }}
        </h2>
    </x-slot>
    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="bg-white overflow-hidden shadow-xl sm:rounded-lg">
                @include('tall-forms::form')
            </div>
        </div>
    </div>
</x-app-layout>
```
### Example wrapper view for Laravel 7
```blade
@extends('layouts.app')
@section('body')
<h2 class="font-semibold text-xl text-gray-800 leading-tight">
    {{ $formTitle ?? null }}
</h2>
<div class="py-12">
    <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
        <div class="bg-white overflow-hidden shadow-xl sm:rounded-lg">
            @include('tall-forms::form')
        </div>
    </div>
</div>
@endsection
```

## 2. Set your default wrapper view in config
Set your default view in the `config/tall-forms.php` file.
```
'wrap-view-path' => 'tall-form-wrapper-layout', //path.name-to-your-blade-view
```

## Livewire routes – Full-Page components [v2 docs->](https://laravel-livewire.com/docs/2.x/rendering-components#page-components)
The wrapper layout is extremely useful if you want to use routes to load a Livewire full-page component.
Example
```php
Route::get('/user/{user?}', UserForm::class);
```

