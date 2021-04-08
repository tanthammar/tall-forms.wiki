![Select](../wiki/select.png)

# Requirements
- Tall-forms minimum: v5.2.2

# Extends [BaseField](../wiki/BaseField) and [Select](../wiki/Select)

# See [Select](../wiki/Select) field for additional methods
* This field uses the Select field and all methods are the same.
* The field value is an array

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
    return MultiSelect::make('Select')
        ->options($options) //see Select or Relations wiki page on how to define options
        ->custom() //optional: save the data with saveFoo() event hook, see custom data page
        ->default(['wf'])
        ->fieldWidth('w-full sm:max-w-sm')
        ->wire('wire:model.defer')// if you don't want a network request on every click in the select
        ->placeholder('Please select one or multiple options')
        ->rules(['nullable', Rule::in(collect($options)->values()->implode(','))]);
}
```

### Blade component
```blade
<x-tall-select :field="$field" />
```

### Styling
Extend Blade component (or override in config file)
```
Tanthammar\TallForms\Components\Select::class
```

### Config options
```php 
//Select placeholders and help, applied as trans(...) or @lang(...)
'multiselect-placeholder' => 'global.multiselect_placeholder', //'Please select one or multiple options ...'
'multiselect-help' => 'global.multiselect_help', //'Press CTRL(Windows) or CMD(Mac), to select/deselect multiple options.'
```
