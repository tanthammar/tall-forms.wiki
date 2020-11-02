![Select](../wiki/select.png)
# Extends [BaseField](../wiki/BaseField) and [Select](../wiki/Select)

# See [Select](../wiki/Select) field for additional methods
This field uses the Select field and all methods are the same. 
Just add `multiple()` to activate it.

### ->multiple()
Allow the user to select multiple options. Will return an array with selected values.

### ->custom()
Define the field as `custom()` to manipulate the field value and manually save the data. 
[See Custom data page](https://github.com/tanthammar/tall-forms/wiki/Custom-Data)
More examples can be found on the [Relations](../wiki/Relations) wiki page.
```
public function saveFoo($validated_value)
{
    // the multiselect returns an array
    dd($validated_value);
}
```

### Example
```php 
public function select()
{
    $options = ['Wifi' => 'wf', 'Bluetooth' => 'bl', 'Ethernet' => 'eth'];
    return Select::make('Select')
        ->options($options) //see Select wiki page on how to define options
        ->custom() //optional: save the data with saveFoo() event hook, see custom data page
        ->multiple()
        ->placeholder('Please select one or multiple options')
        ->rules(['nullable', Rule::in(array_values($options))]);
}
```

### Blade component
```blade
<x-tall-select :field="$field" :temp-key="$temp_key" />
```

### Styling
Extend Blade component (or override in config file)
```
Tanthammar\TallForms\Components\Select::class
```