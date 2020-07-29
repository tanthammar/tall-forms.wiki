# Array Field Declaration (Repeater)

`ArrayField`s are slightly different than `Field`s. They should only be declared within the field `array()` method.
They have most of the same methods available, except for the `file()` and `array()` methods.
They also have a `colspan()` method unavailable to `Field`s.

### `make($name)`

##### `$name`

The name to use for the array field, e.g. `phone_number`. 
Array fields do not use labels. Rather, you should specify a `placeholder()` for them instead.

Example:

    ArrayField::make('phone_number')->input('tel')->placeholder('Phone Number')->rules('required'),

### `array($fields = [])`

Sets the field to be an array of fields.

##### `$fields`

An array of `ArrayField`s or `KeyValField`s to use. [Jump to the array field declaration section](#array-field-declaration) to learn more.

Example:
```php 
    Field::make('Owners')->array([
        ArrayField::make('Full Name')->input()->placeholder('Full Name')->rules('required'),
        ArrayField::make('Phone Number')->input('tel')->placeholder('Phone Number'),
    ]),
    Field::make(trans('fields.name'), 'upfront_name')->keyval([
        KeyValField::make(trans('global.english'), 'en')->input(),
        KeyValField::make(trans('global.swedish'), 'sv')->input(),
    ])->help(trans('fields.upfront_name_hint')),
```

Use the `sortable()` method on the ArrayField to make the array fields sortable:
```php
    Field::make('Owners')->array([
        ArrayField::make('Full Name')->input()->placeholder('Full Name')->rules('required'),
        ArrayField::make('Phone Number')->input('tel')->placeholder('Phone Number'),
    ])->sortable(),
```
