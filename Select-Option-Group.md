![SelectOptGroup](../wiki/select-optgroup.png)

#### Sponsors only field, for included Html 5 Date input - see Field Input wiki page.
Please 💗 [sponsor this package 🔗](https://github.com/sponsors/tanthammar) in order to get access to this field. The **documentation** is available in the sponsor repository.


The `$options` is typically an `Eloquent->groupBy()` query, `callable()`, `Collection` or `Array` 
that returns the following structure


#### Example

```php
$options = [
    'Swedish Cars' => [1 => 'Volvo', 2 => 'Saab'],
    'German Cars' => [3 => 'Mercedes', 4 => 'Audi']
];

SelectOptGroup::make('Select Option Group')
    ->options($options) //Callable, Collection or Array
    ->placeholder('Please select an option')
    ->default(3)
    ->fieldWidth('w-full sm:max-w-sm')
    ->wire('wire:model.defer')// if you don't want a network request on every click in the select
    ->rules(['nullable', Rule::in([1,2,3,4])]);
```

