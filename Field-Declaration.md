All fields must use the make method.

### `make($label, $name = null)`

##### `$label`

The label to use for the form field, e.g. `First Name`.

##### `$name`

The name to use for the form field. If null, it will use a snake cased `$label`.

Basic field example:
```php
 Input::make('First Name')->rules('required|min:2'),
```
    
Relationship field example:
```php
$brand_options = Brand::orderBy('name')->get()->pluck('id', 'name')->all();

Select::make('Brand', 'brand_id')
    ->options($brand_options)
    ->rules(['required', Rule::exists('brands', 'id')])
```