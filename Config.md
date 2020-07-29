# Publishing Files

Publishing files is optional.

Publishing the form view files:

    php artisan vendor:publish --tag=form-views

Publishing the config file:

    php artisan vendor:publish --tag=form-config


config/tall-forms.php
```php
return [

    'storage_disk' => env('FORM_STORAGE_DISK', 'public'),
    'storage_path' => env('FORM_STORAGE_PATH', 'uploads'),
    'arrow-up-icon' => 'light/arrow-up', //used as @svg('light/arrow-up', 'classes')
    'arrow-down-icon' => 'light/arrow-down',
    'trash-icon' => 'light/trash-alt',
    'plus-icon' => 'light/plus-circle',
    'file-icon' => 'light/file-' //used as light/file-{$value['mime_type']}
];

```