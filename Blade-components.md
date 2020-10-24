# Laravel 7 Blade components
All field types except `SpatieTags` has a corresponding Blade component class.
You'll find them in the config file.
You can **extend** them or **replace** them with your own, BUT you must keep the `tall` prefix.

Config file
```php
'components' => [
    'form' => Components\Form::class,
    'label-field-wrapper' => Components\LabelFieldWrapper::class,
    'field-root' => Components\FieldRoot::class,
    'input' => Components\Input::class,
    'image-cropper' => Components\ImageCropper::class,
    'range' => Components\Range::class,
    'textarea' => Components\Textarea::class,
    'checkbox' => Components\Checkbox::class,
    'checkboxes' => Components\Checkboxes::class,
    'radio' => Components\Radio::class,
    'file-upload' => Components\FileUpload::class,
    'select' => Components\Select::class,
    'search' => Components\Search::class,
    'trix' => Components\Trix::class,
]
```

This package also includes some tall-stack form components that you can use anywhere in your project (without making a form).
Registered blade components in the packages service provider.
```php
Blade::component('tall-forms::components.button', 'tall-button');
Blade::component('tall-forms::components.spinners.button', 'tall-spinner');
Blade::component('tall-forms::components.error-icon', 'tall-error-icon');
Blade::component('tall-forms::components.notification', 'tall-notification');
```


# Example Button
```html
<x-tall-button tag="a" :href="route('someroute')" text="Click here" color="blue" />
<x-tall-button type="submit" text="Submit" size="xl" color="green" />
```
properties with default values and options
```php
@props([
'tag' => 'button', //or a
'size' => 'md', //options: xs, sm, md, lg, xl
'type' => 'button', //or submit
'icon' => null, //string
'text' => null, //string
'color' => 'indigo', //options: white, indigo, blue, green, yellow, red, gray, orange, teal
])
```

### Notification component
[See Notifications](../wiki/Notification-trait)

# How to extend a fields Blade component
Let's say you want to extend the FieldRoot

#### 1. Create a Blade component
```
php artisan make:component FieldRoot
```

#### 2. Extend and replace any method
If you want to change the FieldRoot class() method then it's enough to extend the original blade component and replace the `class()` method.
```php 
<?php

namespace App\View\Components;

use Tanthammar\TallForms\Components\FieldRoot as OriginalFieldRoot;
use Tanthammar\TallForms\Traits\Helpers;

class FieldRoot extends OriginalFieldRoot
{
    public function class(): void
    {
        $vertical_space = $this->inArray ? ' tf-fields-root-py-inarray ' : ' tf-fields-root-py-not-inarray '; //this is where you set the vertical spacing
        $colspan = config('tall-forms.col-span-classes')[$this->colspan];
        $class = data_get($this->attr, 'class', config('tall-forms.field-attributes.root.class'));
        data_set($this->attr, 'class', Helpers::unique_words($class . $vertical_space . $colspan));
    }
}
```

#### 3. Import and replace the component in tall-forms config.
```php
<?php
//Import the blade component at the top of your config
use App\View\Components\FieldRoot;

//components
        'field-root' => FieldRoot::class,

```
```
php artisan config:clear
```
```
php artisan view:clear
```

#### 4. Thats all ->  done :)
