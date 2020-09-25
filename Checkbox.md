### Extends BaseField

![Checkbox](../wiki/checkbox.png)

### placeholder($string)
The placeholder attribute becomes the checkbox label

Example:
```
Checkbox::make('Checkbox') //cast to boolean on model
    ->placeholder('The checkbox label')
    ->rules('boolean')
    ->default(1); //equivalent to checked
```