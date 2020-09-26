![KeyVal](../wiki/keyval.png)
# Requirements
* Used for flat `key => value` paired fields. Usually stored in a `json` db column. (Same as a Laravel Nova KeyVal field).
* Do not forget to `$cast` the field to array on the model.

# Extends [BaseField](../wiki/BaseField)

# Additional methods

### ->fields($fields = [ ])
You can use all field types except: `'array', 'keyval', 'repeater', 'checkboxes', 'multiselect'` and `'spatie-tags'` in the KeyVal field.


### ->wrapperClass(string $classes)
 * Applied to the outer wrapper surrounding KeyVal field group
 * Default: `'rounded border bg-gray-50'`

## ->wrapperGrid(string $classes)
 * Defines the css grid for the KeyVal field group
 * Default: `'sm:flex sm:grid sm:grid-cols-12 sm:gap-x-2 sm:gap-y-4'`


### Example
```php 
 KeyVal::make('Bio')->fields([
    Input::make('Profession')->colspan(6)->help('Field help')->rules('required'),
    Input::make('Spouse')->colspan(6)->rules('required'),
    Input::make('Pet')->colspan(6)->help('Field help')->rules('required'),
    Input::make('Children')->colspan(6)->rules('required'),
])
```

### Blade component
There is no blade component for the KeyVal field, it is a plain blade view that wraps each field.

### Styling
Apart from dynamic styling mentioned above, these options in the config file relates to the KeyVal field.
```
config('tall-forms.field-attributes.keyval-wrapper')
config('tall-forms.field-attributes.keyval-wrapper-grid')
```