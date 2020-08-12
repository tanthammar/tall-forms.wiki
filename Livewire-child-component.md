# livewireComponent(`string` $component, `array` $params = [])
You can use a Livewire component as custom view for a field.

- `$component` = the path and name (as `path.name`) to a livewire component
- `$params` = Optional array with parameters to pass to the child component.

### `custom()` or `emitUp()`
In this example we are using the `custom()` method to tell the component that we want to handle this field manually. ([see docs for custom field](https://github.com/tanthammar/tall-forms/wiki/Custom-Field)). Another option could be to do `emitUp()` ([see Livewire docs](https://laravel-livewire.com/docs/events#scope-to-parents)) in the child component to populate a field in the main form component.

### Example
The example is for a fictive `Livewire/App/Tags` component with three properties.
```php
Field::make('Tags')
                ->custom()
                ->colspan(3)
                ->livewireComponent("app.tags",
                    [
                        'model' => $this->model,
                        'tagType' => "event",
                        'setLocale' => "sv"
                    ]),
```
