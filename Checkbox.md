![Checkbox](../wiki/checkbox.png)
# Extends [BaseField](../wiki/BaseField)

# Additional methods

### ->placeholder(string $placeholder)
The placeholder attribute becomes the checkbox label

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