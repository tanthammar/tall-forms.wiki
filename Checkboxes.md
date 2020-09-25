![Checkbox](../wiki/checkboxes.png)
# Extends [BaseField](../wiki/BaseField)

# Additional methods

### ->options(array $options = [])
* Flat key => value based Array.
* You can use a component method that returns an array; ->options($this->someMethod())

### ->callableOptions(callable $callable)
 * The callable should return a flat key => value array.
 * OBSERVE: that this call will be executed on EVERY re-render of the component!
 * Maybe you should consider using the options() method and set the property in mount() instead

### Examples
```php 
/**
 * Checboxes, associative array
 * @return Checkboxes
 */
public function checkboxes()
{
    $options = ['Wifi' => 'wf', 'Bluetooth' => 'bl', 'Ethernet' => 'eth'];
    return Checkboxes::make('Checkboxes')
        ->options($options)
        ->rules(['array', Rule::in(array_values($options))])
        ->default(['wf']);
}
```

```php 
/**
 * Checkboxes where labels = key
 * @return Checkboxes
 */
public function checkboxes()
{
    $options = ['Wifi', 'Bluetooth', 'Ethernet'];
    return Checkboxes::make('Checkboxes')
        ->options($options)
        ->rules(['array', Rule::in($options)])
        ->default(['Wifi']);
}
```

### Blade component
```blade
@foreach($field->options as $value => $label)
        <x-tall-checkboxes
            :field="$field"
            :temp-key="$temp_key"
            :value="$value"
            :label="$label"
            :options-idx="$field->name.$loop->index" />
@endforeach
```

### Styling
Extend Blade component (or override in config file)
```
Tanthammar\TallForms\Components\Checkboxes::class
```