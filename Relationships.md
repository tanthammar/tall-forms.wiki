# `relation()`
## The form component supports all types of relationships!
Just add `->relation()` to any field and handle the data in the `relations()` function. **Make sure that the `name` of the field doesn't collide with a model property.**
```php
Field::make('Attach to Events', 'event_ids')//make sure that the name doesn't collide with a model property
    ->checkboxes($this->events)//if using checkboxes read the documentation about integer values
    ->relation() //tell the component that this field is a relationship
    ->rules('nullable|array|exists:events,id'),
```
Add the `relations()` method to your component. The relationship will be passed as an array with the same `name` as the field. **You are responsible for saving the data**, that is why you can define any type of relationship you want.
```php
    public function relations($relationship_data)
    {
        // the data will be passed as an array with the same name as the field
        $selected_events = data_get($relationship_data, 'event_ids');
    }
```

# Example `ManyToMany` relationship
In this `edit` form example a `Location` can be related to many `Events`.

## Existing relations
We will use a **fake model attribute**, `event_ids`, that does not exist as a column in the database. We use the `beforeFormProperties()` method to set existing relations as an appended attribute before `form_data` is set.

```php
    public function beforeFormProperties()
    {
        $this->model->event_ids = array_map('strval', optional($this->model->events)->pluck('id')->all());
        return true;
    }

```
