![Input](../wiki/input.png)
# Extends [BaseField](../wiki/BaseField)

# Additional methods

### ->type(string $type = 'text')
`$type` = [Html5 input type](https://developer.mozilla.org/en-US/docs/Learn/Forms/HTML5_input_types)
<br>You can omit the `type()` method for text fields.
```php
Input::make('Name')
Input::make('Email')->type('email')
```

### ->autocomplete(string $autocomplete)
Sets the input [autocomplete](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/autocomplete) attribute
```php
Input::make('Password')->type('password')->autocomplete('new-password')
```

### ->prefix(string $prefix)
Sets a prefix text displayed in front of the field, with a gray background.
```php
Input::make('Url')->type('url')->prefix('https://')
```

### ->required()
Adds the required attribute to the input field
```php
Input::make('Name')->required()
```
### ->placeholder(string $placeholder)
```
Input::make('Department')->placeholder('Example: Sales, Marketing, Finance')
```
### ->icon(string $icon) [see Icons page->](../wiki/Icons)
- `$icon` = "path/file-name".
- Display an icon in front of the field on a gray background. 
- The icon is placed before the prefix, if both are applied.
```php
Input::make('Url')->type('url')->icon('light/globe')
```

### `->step()` `->min()` `->max()` //applicable to some field types
These methods apply the equivalent attribute to the input field, but have no effect on incompatible field types.
```php
->step(float|string $step)
->min(float|string $min)
->max(float|string $max)
```
Example,  `<input type="number" step="2" min="5" max="10" />`
```
 Input::make('Number')
    ->type('number')
    ->prefix('#')
    ->step(2)
    ->min(5)
    ->max(10)
    ->rules('required|integer')
```


### Example
```php 
Checkbox::make('Checkbox') //cast to boolean on model
    ->placeholder('The checkbox label')
    ->rules('boolean')
    ->default(1); //equivalent to checked
```

### Blade component
```blade
<x-tall-checkbox
    :field="$field"
    :temp-key="$temp_key"
/>
```

### Styling
Extend Blade component (or override in config file)
```
Tanthammar\TallForms\Components\Checkbox::class
```