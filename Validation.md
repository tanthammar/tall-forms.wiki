### `rules($rules)`

Sets the [Laravel validation rules](https://laravel.com/docs/master/validation#available-validation-rules) to use for the field.

##### `$rules`

A string or array of Laravel validation rules.

Example using a string:

    Field::make('Name')->input()->rules('required|min:2'),
    
Example using an array:

    Field::make('City')->input()->rules(['required', Rule::in(['Toronto', 'New York']), new MyCustomRule]),





