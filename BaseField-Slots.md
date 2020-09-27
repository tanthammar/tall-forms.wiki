# Display text
### ->before(string $text)
### ->after(string $text)
### ->above(string $text)
### ->below(string $text)

### ->help(string $help)

-------------

# Replace field slots with custom views
### ->view(string $your_on_your_own_blade_view)
- Display a custom view instead of the default field view
- `@param string $blade_view_to_include` example 'path/blade-view-to-include'
### ->beforeView(string $blade_view_to_include)
### ->afterView(string $blade_view_to_include)
### ->afterLabelView(string $blade_view_to_include)

-------------
# Label related
### ->hideLabel()
### ->labelWidth(string $class)
- Used only in inline form
- Default sm:w-1/3
### ->labelAlign(string $class)
### ->afterLabel(string $text)
### ->labelSuffix(string $string)
- useful if you want to append (*) to the label on required fields
```php 
Input::make('Name')->required()->labelSuffix('(*)')
```

--------------
# Field value
### ->default($default)
Used for the reset button and to display an initial value if none exists on the model.
