# You can display a field based on a condition. 

### Only `null` or `Field::make()` are allowed conditional values.

# Component property value example:
```php
    public function fields()
    {
        return [
           filled($this->events) ? Field::make('Conditional Field 1')->input() : Field::make('Conditional Field 2')->input(),
        ];
   }
```

# Method value example:
```php
public function conditional()
{
   if($this->something === "No") {
    return false; //the field will be omitted
   } else {
    return true; //the field will be included
   }
}

//this field will be omitted if the method returns false
public function fields()
{
    return [
        $this->conditional() ? Field::make('Conditional Field')->input() : null,
    ];
}
```