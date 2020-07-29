# KeyVal Field Declaration
Used for flat `key => value` paired fields. Usually saved as a `json` db column on the model. Same as Nova KeyVal field.

**Do not forget to ``$cast`` the field to array on the model.**

`KeyValField`s are slightly different than `Field`s. They should only be declared within the field `array()` method.
They have most of the same methods available, except for the `file()` and `array()` methods.
They also have a `colspan()` method unavailable to `Field`s.

### `make($name)`

##### `$name`

The name to use for the array field, e.g. `phone_number`. 
Array fields do not use labels. Rather, you should specify a `placeholder()` for them instead.

Example:

    KeyValField::make('phone_number')->input('tel')->placeholder('Phone Number')->rules('required'),

### `keyval($fields = [])`

Sets the field to be an array of fields.

##### `$fields`

An array of `KeyValField`s to use.

Example use with a Spatie laravel-translatable field:
```php
Field::make(trans('fields.name'), 'name')->keyval([
                KeyValField::make(trans('global.english'), 'en')
                    ->input()
                    ->placeholder(trans('fields.name-english'))
                    ->rules('required|string|between:5,100')
                    ->colspan(6),
                KeyValField::make(trans('global.swedish'), 'sv')
                    ->input()
                    ->placeholder(trans('fields.name-swedish'))
                    ->rules('required|string|between:5,100')
                    ->colspan(6),
])->help(trans('fields.upfront_name_hint')),
```
