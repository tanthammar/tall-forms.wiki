Apart from Livewire default lifecycle hooks [see Livewire docs->](https://laravel-livewire.com/docs/lifecycle-hooks) this package has a fix and an extra method.

### `fields_updated($field)`
**Executes BEFORE field validation and AFTER field value is updated**

If you wish to use a single method for all fields you can use this method.

Example:
```php
    public function fields_updated($field, $value)
    {
        if ($field == 'form_data.price') $this->form_data['price'] = round($this->form_data['price'], 2);
        if ($field == 'form_data.some_other_field')//... do something
    }
```

### `updatedFoo($value)` //fix for Livewire array field
**Executes BEFORE field validation and AFTER field value is updated**

The default Livewire way to manipulate data when a field is updated is to add an `updatedFieldName()` method to your component.
This is not working with the form-component because the field is accessed via the `field_data` array AND Livewire method naming does not support array fields. To get around it, this package has added a fix.

#### You do NOT have to prefix with `FormData`

- Example method name for an array field `form_data.people.name` will become `updatedPeopleName($value)`
- Example method name for `form_data.some_field_name` will become `updatedSomeFieldName($value)` 

Example from above, the `form_data.price` field would become
```php
    public function updatedPrice($value)
    {
        $this->form_data['price'] = round($value, 2);
    }
```

### `saveFoo()` //manually saving data, custom hook for this package
**Executes AFTER field validation and AFTER the model is created or updated**, meaning that you have access to `$this->model` even if it is a `create` form.

**All fields** can be accessed after the model is saved. If you have declared any **custom fields** or **relationships** they, will be excluded from the default save method, so you must save them yourself via this method.

#### You do NOT have to prefix with `FormData`

- Example method name for an array field `form_data.people.name` will become `savePeopleName($value)`
- Example method name for `form_data.some_field_name` will become `saveSomeFieldName($value)` 

**The data is accessed via** `data_get($custom_data, 'foo')`, `data_get($relationship_data, 'foo')` or the fields `name` property, like `$this->foo`, depending on how you setup your form

