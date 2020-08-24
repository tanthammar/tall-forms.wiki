# `relation()`
## The form component supports all types of relationships!
Just add `->relation()` to any field and handle the data in the `saveFoo()` function. Instead of writing default methods to support all Laravel relationships the saveFoo() method gives you total freedom on how you want to manipulate the data before it is being saved. This way you can define any type of relationship you want. 

# You are responsible for saving the data
The relationship fields are ignored in the default save method. If you do not handle it with the `saveFoo()` method it will be as if it didn't exist in the form at all. The method is executed **after** the model is saved.


Define the field
```php
Field::make('Attach to Events', 'event_ids')//make sure that the name doesn't collide with a model property
    ->checkboxes($this->events)//if using checkboxes read the documentation about integer values
    ->relation() //tell the component that this field is a relationship
    ->rules('nullable|array|exists:events,id'),
```

# saveFoo() - save the data
You must save the data your self, the relationship fields are excluded from the default save method. You can omit `FormData` in the methods name, if it is an array like `form_data.organization.name` the method name becomes `saveOrganizationName()`

**The data is accessed via** `data_get($relationship_data, 'customname')` or the fields `name` property, like `$this->fieldname`, depending on how you setup your form
Add the `saveFoo()` method to your component. The relationship will be passed with the same `name` as the field. 
```php
    public function saveFoo()
    {
        // the field data is accessed via the fields name property
        $selected_events = data_get($relationship_data, 'event_ids');
        //or depending on your form setup
        $selected_events = $this->event_ids;
        // save the data
        $this->model->...
    }
```

# Note: `BelongsTo` relationship
You usually **don't have to use the `relation()` option** for a  BelongsTo relationship because you can use a simple `select` field. 

Example BelongsTo, no->relation() needed.
```php
//Populate a property in the components mount() method to setup the options for the select.
$this->belongsToOptions = //some query()->toArray() as [$key => $value]

//in the fields() method
Field::make('Belongs To', 'some_model_id')
  ->select($this->belongsToOptions)
  ->rules([
   'required',
   'exists:some-table,id',
   Rule::in(array_values($this->belongsToOptions))
  ])
  ->placeholder("Select a model"),
```

#

# Auto populate the relationship field if there is only one value
[See the `autoSelectSingleArrayValue()` docs ->](https://github.com/tanthammar/tall-forms/wiki/Methods#autoselectsinglearrayvaluestring-arrayname-string-field)

#


# Example `ManyToMany` relationship
In this `edit` form example a `Location` can be related to many `Events`.


## Existing relations and options
We will use a **fake model attribute**, `event_ids`, that does not exist as a column in the database. We use the `beforeFormProperties()` method to set existing relations as an appended attribute before `form_data` is set.

We also need to get available `events` to use as options for the checkboxes.

```php
    public function beforeFormProperties()
    {
        // get existing relations, read the checkboxes docs about integer values
        $this->model->event_ids = array_map('strval', optional($this->model->events)->pluck('id')->all());
        
        // set the checkboxes options
        $this->events = Event::query()->teamFilter()->select('id', 'name')->get()->pluck('id', 'name')->all();
    }

```

## Define the field
We will use `checkboxes` to display available events in the form. We also check if there are any available Events before adding the field to the form. Add the `relation()` property to the field.

```php
    public function fields()
    {
        return [

            filled($this->events) ? Field::make('Attach to Events', 'event_ids')
                ->checkboxes($this->events)
                ->relation()
                ->placeholder(trans('global.select').' '.trans('crud.event.title_singular'))
                ->rules('nullable|array|exists:events,id') : null,
        ];
    }
```

## Save the data
Add the `saveFoo()` to the component.
```php
public function saveEventIds()
{
    //get the options that the user selected via the field name
    $selected_events = data_get($relationship_data, 'event_ids');
    
    //if the user unselected all available options it means we have to detach any existing relations
    if (blank($selected_events)) {
        $this->model->events()->detach(); //detach all existing relations
    } else {
    //in this example we scoped the events to the users current team, so we check which events the user is allowed to attach
    //this is also a good example on how to validate the submitted data
    $allowed_to_sync = filled($selected_events) ? array_intersect($selected_events, array_values($this->events)) : [];
    if (filled($allowed_to_sync)) $this->model->events()->sync($selected_events);
    }
}
```