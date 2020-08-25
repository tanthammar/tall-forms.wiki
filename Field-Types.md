### `input($type = 'text')`

Sets the field to be an `input` element. Defaults to `text`. **`$type`** = Any [html5 input type](https://developer.mozilla.org/en-US/docs/Learn/Forms/HTML5_input_types)

    Field::make(trans('fields.title'), 'title')->input(),
    Field::make('Email')->input('email'),

### `input('hidden')`

You can add a hidden field to your form. Tip: Combine it with a `default()` value and `autocomplete()` to avoid problems. It will be added as a standard text input with the type hidden. 

This is the contents of the blade template for a hidden input:

```html
<input wire:model="{{ $field->key }}" name="{{ $field->key }}" type="hidden" :autocomplete="$field->autocomplete" />
```

### `textarea($rows = 2)`

Sets the field to be a `textarea` element. **`$rows`** = The amount of rows to use for the textarea. Defaults to `2`.

    Field::make('Description')->textarea(5),

    Field::make(trans('fields.description'), 'description')->textarea(8),


### `select($options = [])`

Sets the field to be a `select` dropdown element. **`$options`** = An array of options to use for the select.

Example using a sequential array:

    Field::make('Colors')->select(['Red', 'Green', 'Blue']),
    
Example using an associative array:

    Field::make('Colors')->select(['Red' => '#ff0000', 'Green' => '#00ff00', 'Blue' => '#0000ff']),

When using associative arrays, the keys will be used for the option labels, and the values for the option values.


### `checkbox()`

Sets the field to be a `checkbox` element. Checkbox fields should have a nullable `boolean` database column.

Example migration:

    $table->boolean('accepts_terms')->nullable();
    
Example field declaration:

    Field::make('Accepts Terms')->checkbox()->placeholder('Do you accept our TOS?')->rules('accepted'),

    
If a `placeholder()` is specified, it will be displayed to the right of the checkbox. Pass `null` to the fields `$label` property if you want to hide it.
```php
   Field::make(null, 'show_opening_hours')->checkbox()->placeholder(trans('fields.show_opening_hours'))->rules('accepted'),
```


### `checkboxes($options = [])`

Sets the field to be multiple `checkbox` elements. **`$options`** = An array of options, **WITH STRING VALUES**, to use for the checkboxes. Works the same as the `select()` method.

Checkboxes fields should have a nullable `text` or `json` database column, and be cast to `array` in your model.

Example migration:

    $table->text('features')->nullable();

Example model casting:

    protected $casts = ['features' => 'array'];

Example field declaration:

    Field::make('Features')->checkboxes(['Stereo', 'Bluetooth', 'Navigation'])->rules('required|min:2'),

$options = [] **WITH STRING VALUES**
If you pass an array with integers, the checkboxes will not work. [See this Laravel Playground example](https://laravelplayground.com/#/snippets/a79f70cc-0c55-4df0-944b-e7465309d52b).

Convert array with integers to string values

    $array_with_strings = array_map('strval', $array_with_integers);
    




### `radio($options = [])`

Sets the field to be a `radio` element. **`$options`** = An array of options to use for the radio. Works the same as the `select()` method.

    Field::make('Fuel Type')->radio(['Gas', 'Diesel', 'Electric'])->default('Diesel'),

### `relation()`

[See Relationships page](https://github.com/tanthammar/tall-forms/wiki/Relationships)


### `custom()`

[See Custom Field page](https://github.com/tanthammar/tall-forms/wiki/Custom-Field)


# Important for date inputs
It is important to cast the dates to the correct date format depending on which input type you choose. 

The browser html5 native date picker formats:
- datetime-local input type, requires dateformat `Y-m-d\TH:i`.
- date input type, requires dateformat `Y-m-d`,

You can cast the date field to the correct format with the field `default()` method.

Example
```php
Field::make(trans('fields.start_at'), 'start_at')
->input('datetime-local')
->default(now()->addDays(10)->format('Y-m-d\TH:i')),

```