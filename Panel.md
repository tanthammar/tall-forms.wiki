#### Sponsors only
Please 💗 [sponsor this package 🔗](https://github.com/sponsors/tanthammar) in order to get access to Panels. 
The **documentation** is available in the sponsor repository.

# Extends [BaseField](../wiki/BaseField)

## Combine with other fields
You can use normal fields and panels in the same form
![Panels](../wiki/PanelCombineWithOtherFields.png)

## Validation errors below each field
![Panels](../wiki/PanelErrors.png)

## ->childColspan(int $cols) 
Set nested field colspan
![Panels](../wiki/PanelSetChildrenColspan.png)

### ->childStacked()
* Apply `$field->stacked()` to all nested fields, can be overridden in each field.

### ->childInline()
* Apply `$field->inline()` to all nested fields, can be overridden in each field.

## Icons
* Same as `Input` field. `->icon()`, `->tallIcon()`, `->htmlIcon()`.
* [Read more on the `Input` page ->](https://github.com/tanthammar/tall-forms/wiki/Input#-iconstring-blade_ui_icon_path-blade-ui-kit-icons)

# Example
```php
Panel::make('Address')->fields([
    Input::make('Street')->rules('required'),
    Input::make('City')->rules('required'),
])->tallIcon('icons.add-outline')
  ->childColspan(6)
  ->stacked(),
  
Panel::make('Bio')->fields([
    KeyVal::make('Personal')->fields([
        Input::make('Profession')->help('Field help')->rules('required|in:sales,programmer,marketing'),
        Input::make('Spouse')->rules('required'),
        Input::make('Pet')->help('Field help')->rules('required'),
        Input::make('Children')->rules('required'),
    ])->childColspan(6),
])->tallIcon('icons.add-outline'),
```

