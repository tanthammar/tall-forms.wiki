# `custom()`
If you want to be in control of how a field is saved add the custom() option to the field

```php
    Field::make('My custom field', 'customname')
      ->input()
      ->custom()
      ->rule('required'),
```

# custom_fields(array $custom_data)
You have to add the `custom_fields($custom_data)` method to the form component, to save the data. The data is accessed via the fields `name` property. The field is ignored in the normal save method. 

### The method is executed **AFTER** the model is saved.
Meaning that you have access to `$this->model` even if this is a `create` form.

```php
public function custom_fields($custom_data)
    {
        // get the field value via the fields name property
        $custom_name_form_data = data_get($custom_data, 'customname');
        //save the data
        if (filled($this->model)) $this->model-> ...
    }
```

# `view(string $bladefile)`
A nice combination is to use the custom property together with a custom view. This way you can make any field you want.

```php
Field::make('My custom field', 'customname')
      ->custom()
      ->view('path.mybladeview')
      ->rule('required'),
```

