# Laravel 7 Blade components
This package includes some form components that you can use anywhere in your project (without making a form component).

Registered blade components in the packages service provider.
```php
Blade::component('tall-forms::components.button', 'button');
Blade::component('tall-forms::components.input', 'tall-input');
Blade::component('tall-forms::components.checkbox', 'tall-checkbox');
Blade::component('tall-forms::components.radio', 'tall-radio');
Blade::component('tall-forms::components.select', 'tall-select');
Blade::component('tall-forms::components.textarea', 'tall-textarea');
Blade::component('tall-forms::components.label', 'tall-label');
Blade::component('tall-forms::components.error-icon', 'tall-error-icon');
Blade::component('tall-forms::components.field-wrapper', 'tall-field-wrapper');
```

Example use, input component
```html
<x-tall-input type="email" />
```

More docs coming soon