# `custom()`
If you want to be in control of how a field is saved add the custom() option to the field

```php
    Field::make('My custom field', 'foo')
      ->input()
      ->custom()
      ->rule('required'),
```

# saveFoo() - save the data
You must save the data your self, the custom fields are excluded from the default save method. You can omit `FormData` in the methods name, if it is an array like `form_data.name.sv` the method name becomes `saveNameSv()`

**The data is accessed via** `data_get($custom_data, 'customname')` or the fields `name` property, like `$this->fieldname`, depending on how you setup your form

### The method is executed **AFTER** the model is saved.
Meaning that you have access to `$this->model` even if this is a `create` form.

```php
public function saveFoo()
    {
        // get the field value via the fields name property
        $field_value = data_get($custom_data, 'foo');
        //or
        $field_value = $this->foo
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

