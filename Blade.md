# Laravel 7 Blade components
This package includes some tall-stack form components that you can use anywhere in your project (without making a form).

Registered blade components in the packages service provider.
```php
Blade::component('tall-forms::components.button', 'button');
Blade::component('tall-forms::components.spinners.button', 'tall-spinner');
Blade::component('tall-forms::components.input', 'tall-input');
Blade::component('tall-forms::components.checkbox', 'tall-checkbox');
Blade::component('tall-forms::components.radio', 'tall-radio');
Blade::component('tall-forms::components.select', 'tall-select');
Blade::component('tall-forms::components.textarea', 'tall-textarea');
Blade::component('tall-forms::components.label', 'tall-label');
Blade::component('tall-forms::components.error-icon', 'tall-error-icon');
Blade::component('tall-forms::components.field-wrapper', 'tall-field-wrapper');
Blade::component('tall-forms::components.notification', 'tall-notification');
```

# Input
```html
<x-tall-input type="email" />
```
```
@props([
    'colspan' => 6,
    'field' => "",
    'label' => null,
    'id' => null,
    'type' => 'text',
    'prefix' => null,
    'icon' => null,
    'autocomplete' => null,
    'placeholder' => null,
    'help' => null,
    'errorMsg' => null,
    'fieldClass' => null,
])
```

# Button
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
# Checkbox
# Radio
# Select
# Textarea
# Label
# Error icon
# Field Wrapper
# Notification
[See Notifications](https://github.com/tanthammar/tall-forms/wiki/Notification-trait)

More docs coming