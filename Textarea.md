![Textarea](../wiki/textarea.png)
# Extends [BaseField](../wiki/BaseField)

# Additional methods

### ->rows(int $rows)
Initial number of rows, the textarea is resizable.

### ->placeholder(string $placeholder)
Add a placeholder attribute to the textarea.

### ->required()
Add the required attribute to the textarea.

### Example
```php 
Textarea::make('Textarea')
    ->placeholder('Tell me a story')
    ->rows(3)
    ->required()
    ->rules('required|string')
```

### Blade component
```blade
<x-tall-textarea 
    :field="$field" 
    :temp-key="$temp_key"/>
```

### Styling
Extend Blade component (or override in config file)
```
Tanthammar\TallForms\Components\Textarea::class
```