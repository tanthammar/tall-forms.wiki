# Component parameters related to styling
```
    public bool $inline = true;
    public string $inlineLabelAlignment;

    public string $labelW;
    public string $fieldW;
```


### $inline

true
![Inline](../wiki/inline.png)

false

![Stacked](../wiki/stacked.png)


### $inlineLabelAlignment
- A class to align the label in the label column, 
default is `config('tall-forms.component-attributes.inline-label-alignment')`.

### $labelW
- A class to align the label in the label column, 
- default is ` config('tall-forms.component-attributes.label-width')`.

### $fieldW
- A class to align the label in the label column, 
- default is `config('tall-forms.component-attributes.field-width')`.

### Other styling options = **tall-forms config file**.
```
php artisan vendor:publish --tag=form-config
```
