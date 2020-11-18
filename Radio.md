![Radio](../wiki/radio-img.png)
# Extends [BaseField](../wiki/BaseField)

# Additional methods

### ->options($options)
* A list or flat key => value based Array, Collection or Closure.
* `@param array|\Closure|\Illuminate\Support\Collection $options`
* OBSERVE: if you use a callable, it will be executed on EVERY re-render of the component! Maybe you should consider setting the $options in mount() instead?
* You can use a component method that returns an array; ->options($this->someMethod())

### Examples
```php 
/**
 * Radio, associative array
 */
 $options = ['Wifi' => 'wf', 'Bluetooth' => 'bl', 'Ethernet' => 'eth'];
return Radio::make('Radio')
    ->options($options)
    ->rules([Rule::in(array_values($options))])
    ->default('wf');
```

```php 
/**
 * Radio where labels = key
 */
$options = ['Wifi', 'Bluetooth', 'Ethernet'];
return Radio::make('Radio')
    ->options($options)
    ->rules([Rule::in($options)])
    ->default('Wifi');
```

### Blade component
```blade
@foreach($field->options as $value => $label)
    <x-tall-radio
        :field="$field"
        :value="$value"
        :label="$label"
        :options-idx="$field->name.$loop->index" />
@endforeach
```

### Styling
Extend Blade component (or override in config file)
```php 
Tanthammar\TallForms\Components\Radio::class
```

Theme
```css
    /* Radio */
    /* If you want to change the color, see tailwind custom form documentation */
    .tf-radio {
        @apply mt-1 h-4 w-4;
    }
    .tf-radio-label {
        @apply text-sm text-gray-900;
    }
    .tf-radio-label-spacing {
        @apply ml-2 block;
    }
```