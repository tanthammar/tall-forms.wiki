### `rules($rules)`

Sets the [Laravel validation rules](https://laravel.com/docs/master/validation#available-validation-rules) to use for the field.

##### `$rules`

A string or array of Laravel validation rules.

Example using a string:

    Field::make('Name')->input()->rules('required|min:2'),
    
Example using an array:

    Field::make('City')->input()->rules(['required', Rule::in(['Toronto', 'New York']), new MyCustomRule]),


### `fields_updated($field)`
**Executes BEFORE field validation**

The default Livewire way to manipulate data when a field is updated is to add an `updatedFieldName()` method to your component.
This is not working with the form-component because the field is accessed via the `field_data` array. To get around it, you can add this package method to your form component

Example:
```php
    public function fields_updated($field)
    {
        if ($field == 'form_data.price') $this->form_data['price'] = round($this->form_data['price'], 2);
    }
```


